# OZO Meshtastic Time and Weather: onboarding plan (variant 1)

Written 2026-12-04 by Snakey. Status: draft, awaiting the human's approval.

## Context

OZO Meshtastic Time and Weather is a Python service for Debian-based Linux,
tested on a Raspberry Pi Zero W. It reads GPS time from `gpsd`, fetches
forecasts, observations and alerts from the NWS API, and broadcasts compact
messages to a Meshtastic LoRa mesh on a schedule, through a USB/serial radio
or `meshtasticd` over TCP. It's released as version 1.0.0 under GPL version 2,
installed by `install.sh` as a systemd service with its own venv in
`/opt/ozo-meshtastic-tw`.

The code is in better shape than most first-time onboardings: consistent
house-style docstrings, careful retry logic, a hardened-ish systemd unit, a
post-install radio check, and a small test suite. The work below is about
making that quality measurable and reproducible, not a rescue.

**Backwards compatibility:** the configuration keys, command-line options
(`--config`, `--once`, `--dry-run`, `--check`), install paths, service and
user names, and message formats are the public interface. Every change in
this plan keeps them working; anything that can't is raised with the human
first.

## Part A: Read and understand the project (M1)

Done 2026-12-04, except for the open questions.

1. Read in full: `ozo_meshtastic_tw.py`, `check_radios.py`, `install.sh`,
   `uninstall.sh`, the systemd unit, `config.example.json`,
   `requirements.txt`, `.gitignore`, both test files. Skimmed the README by
   heading and searched it for venv, test, API key and licence details.
2. Ran the existing suite: `Scripts\python.exe -m unittest discover -s tests`,
   8 tests, all pass.
3. Recorded the architecture, commands and pitfalls in
   [../KNOWLEDGE.md](../KNOWLEDGE.md).
4. Still open, for the human: the deployed Python version on the Pi, the
   licence wording (GPL-2.0-only or "or later"), and whether pinning
   deployed dependencies is acceptable. See [../STATUS.md](../STATUS.md).

## Part B: Initial code review by Snakey (M2)

**Setup.** Create a fresh venv outside the repo (for example in the session
scratchpad) so the review doesn't depend on the stale in-repo venv:
`python -m venv <dir>`, then `<dir>\Scripts\pip install -r requirements.txt
ruff mypy pytest`. Run, from the repo root:

- `ruff check .` and `ruff format --check .` (with a temporary config that
  excludes `Lib/`, `Scripts/` and `Include/`, or with `--exclude`)
- `mypy ozo_meshtastic_tw.py check_radios.py` (expect mostly "untyped"
  results; the code has no type hints yet)

Record the raw counts in the review, then group findings by severity. These
are the findings already visible from reading; the review confirms them and
adds what the tools find.

### Must fix (provisional)

- **M-1: Unvalidated `schedule.times` can crash-loop the service.**
  `load_config` (`ozo_meshtastic_tw.py:91`) only validates the window and
  interval when `times` is empty; a bad entry such as `"7:00am"` or `"25:00"`
  passes and then raises in `next_run` (`:938`, `:940`), which `main` calls at
  `:1396` outside the `try`. The service exits and restarts every 30 seconds.
  Fix: validate every `times` entry with `_parse_hhmm` in `load_config`, and
  add a test that fails on the old code. To confirm by test before fixing.
- **M-2: Deployed dependencies aren't pinned.** `requirements.txt` has lower
  bounds only, and `install.sh` installs the newest releases on every install
  or upgrade, so two Pis installed a week apart can run different
  `meshtastic` versions. Fix: add a constraints or lock file generated from a
  tested environment on Linux (`pip freeze` or `uv pip compile`) and use it
  in `install.sh` (`pip install -r requirements.txt -c constraints.txt`).
  Needs the human's agreement (open question).

### Should fix

- **S-1: The repo root doubles as a venv.** `Lib/`, `Scripts/`, `Include/`
  and `pyvenv.cfg` are gitignored and were never committed (checked with
  `git log --all`), so nothing leaks. But it mixes ~40 third-party packages
  with the source, confuses tools (Ruff, grep and editors walk into `Lib/`),
  and the venv was created at an old path. Fix: use `.venv/` (add it to
  `.gitignore`), and update the README's development notes. The human
  decides; it's a workflow change.
- **S-2: No `pyproject.toml`.** Add one with `requires-python` (set after
  checking the Pi's Python version), dependencies, and `[tool.ruff]`,
  `[tool.mypy]` and `[tool.pytest.ini_options]` sections. It doesn't need to
  become an installable package; the scripts can stay as they are.
- **S-3: No type hints.** Public functions have none. Add hints function by
  function, starting with pure functions (`load_config`, `next_run`,
  `build_message`, `filter_alerts`), and get mypy passing.
- **S-4: Broad `except Exception`.** Used in `with_retry`, `get_weather`,
  `build_messages`, `send_messages`, `check` and the service loop. Most are
  deliberate (one failed dataset mustn't stop a broadcast) and log the error,
  so this is a review of each, not a blanket change. `check_radios.run_checks`
  also catches `SystemExit`; confirm why (KNOWLEDGE.md hypothesis).
- **S-5: `with_retry` returns `None` silently if `attempts < 1`.**
  `load_config` prevents it today, but the function shouldn't rely on that.
- **S-6: Paths use `os.path` and `open()`, not `pathlib`.** Small change in
  `state_path`, `seconds_since_last_send`, `record_send` and `load_config`.

### Consider

- `print` is used for `--dry-run` and `--check` output. That's correct for
  interactive modes; the service loop already uses `logging`. Keep as is.
- `_f_*` renderers take an untyped `ctx` dictionary; a small dataclass would
  make the contract explicit and typable.
- `next_run` builds local times with `datetime.replace`, which doesn't handle
  DST gaps and overlaps explicitly. Test around DST changes in M4 before
  deciding whether it matters.
- `ozo_meshtastic_tw.py` is 1,400 lines in one file. Splitting is optional;
  don't do it before tests exist.

### Secrets

The NWS `api_key` is optional and empty in the example; `config.json` is
gitignored; the installed config is `root:ozo-meshtastic` mode 0640. No
secrets were found in tracked files. The key is sent only as an `X-Api-Key`
header over HTTPS to the configured `api_url`. PaulBlart should confirm (see
below), including that the key never reaches the logs.

### Is Python the right tool?

Yes. This is network I/O, a little arithmetic and a radio library that only
exists in Python. Performance is irrelevant at one message an hour.

## Part C: Comments and documentation pass with Commela (M3)

After M2, so the docs describe the reviewed code.

1. Commela checks the comments against the OZO house style (they largely
   follow it already) and against the code after any M2 fixes.
2. She reviews the README for accuracy: the test command, the development
   notes about the repo-root venv (after S-1), and any new constraints file
   or `pyproject.toml`.
3. She adds the README credits section, naming the consultant and the agents
   listed under Contributors in [../README.md](../README.md). The README's
   existing Attribution section credits earlier AI assistance (Copilot SDK in
   VS Code); keep that accurate.
4. Accessibility check of the README (heading structure, link text, tables).

## Part D: Automated test suite (M4)

**Status: a suite exists but covers very little, which is high priority under
the testing standard.** The tests under `Lib/site-packages` belong to
third-party packages and don't count. The project's own `tests/` folder has 8
unittest tests: 7 for `send_messages` and the `post_send_delay_seconds`
validation, and 1 that parses the systemd unit. They pass. Everything else,
including the scheduler, the message builder, the NWS client and the config
validation, is untested.

**Proposal:** adopt pytest as the runner (it runs the existing unittest tests
unchanged, so nothing is thrown away) and add tests in new files. Mock every
external system so the suite runs on Windows and in CI:

- **Radio:** patch `open_interface` with a `Mock` (as the existing tests do).
  No `meshtastic` import is needed in tests.
- **NWS API:** patch `requests.get` (or use the `responses` library, one
  added test dependency) with fixture JSON for `/points`, forecast,
  hourly forecast, stations, observations and alerts, saved under
  `tests/fixtures/`.
- **gpsd:** patch `socket.create_connection` with a fake socket that returns
  scripted chunks, including split lines and non-JSON lines.
- **Time:** pass fixed aware datetimes; patch `time.sleep` and `time.time`.

Tests to add, by area:

| Area | Cases |
|---|---|
| `load_config` | Valid example config; every `ValueError` branch; retired `quiet_hours`; bad `schedule.times` (M-1, fails on old code) |
| `next_run` | Times list today and tomorrow; window across midnight; interval anchoring; no future slot; DST spring-forward and fall-back in `America/Denver` |
| Message building | Each `_f_*` renderer, compact and full; `_fit` byte limit and multi-byte truncation; inline and separate alerts; "weather unavailable" |
| NWS | `filter_alerts` severity, include and exclude; `get_weather` isolates failures per dataset; point lookup failure; `_summarize_observation` trend; `_transient` HTTP codes |
| gpsd | First TPV with fix returned; mode below 2 skipped; timeout raises `RuntimeError` |
| Sun and moon | Known sunrise and sunset for a fixed date and place (within a minute or two); polar day and night; moon phase at a known full moon |
| `check_radios` | Hints for refused, unreachable, permission and TCP failures; fixed location turns a GPS failure into a warning |
| Modes | `main` rejects `--dry-run` without a TTY; `--check` exit code |

Then:

1. Document the command in the README and in KNOWLEDGE.md:
   `python -m pytest` (keep `python -m unittest discover -s tests` working
   too).
2. Add a CI workflow that runs Ruff and pytest on Linux and Windows, on the
   oldest supported Python and 3.14 (ask the human first).
3. Contesta comes in once the suite is meant to be complete, to run and
   audit it.

Live tests against real hardware stay manual (the README's `--check`,
`check_radios.py` and `--dry-run` steps).

## Teammates

- **Linny:** the systemd unit (`ProtectSystem=full` could be `strict` with
  `StateDirectory` already set; `PrivateTmp`, `ProtectKernel*`,
  `RestrictAddressFamilies` and similar), `install.sh` and `uninstall.sh`
  (idempotence, upgrade path, apt in a script), and Raspberry Pi OS
  deployment (Python version on the Pi, armv6 wheels for the Pi Zero W).
  Snakey and Linny pair on this.
- **PaulBlart:** the NWS API key handling (config permissions, never logged),
  the install script running pip as root from PyPI without pins (supply
  chain, links to M-2), and the Pi as a network-exposed device.
- **Lawra:** the project is GPL version 2 and `meshtastic` is
  GPL-3.0-only; she should check compatibility and the licence wording
  ("only" or "or later"). Nothing third-party is vendored in git (the
  `Lib/` packages are an ignored local venv), so there's no vendored-licence
  question unless the human plans to ship a bundled build.
- **Electra:** only if radio hardware choices come up again, for example
  replacing the Waveshare SX1262 HAT the README marks as unsuitable.
  Not needed for the code review.
- **Commela:** Part C.
- **Contesta:** end of Part D.
