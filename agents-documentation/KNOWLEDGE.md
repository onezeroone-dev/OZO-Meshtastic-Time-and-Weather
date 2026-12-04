# Knowledge

Labels: **Verified** (observed or tested, with evidence) · **Inferred**
(reasoned, not tested) · **Hypothesis** (to be tested)

## Environment and commands

- **Test command** (from the repo root, using the on-disk venv on Windows):
  `Scripts\python.exe -m unittest discover -s tests`. Result on 2026-12-04:
  `Ran 8 tests ... OK`. **Verified** (2026-12-04, run by Snakey). This is the
  command in the project README's "Development notes". pytest isn't installed
  in the venv yet; pytest can run these unittest tests unchanged once it is
  (**Inferred**).
- `python -m unittest discover -s tests -t .` fails with "Start directory is
  not importable", because `tests/` has no `__init__.py`. Use the command
  above. **Verified** (2026-12-04).
- The repo root is itself a Windows venv: `Lib/`, `Scripts/`, `Include/` and
  `pyvenv.cfg` sit next to the source. They're excluded by `.gitignore` and
  have never been committed (`git log --all --name-only` lists no `Lib/`
  path). **Verified** (2026-12-04).
- `pyvenv.cfg` records `version = 3.14.7` and a creation path of
  `C:\Users\aliev\Git\OZO-Meshtastic-Time-and-Weather` (the repo has since
  moved under `Git\Orchestrator`). The interpreter still runs and reports
  Python 3.14.10, because the base install was upgraded in place. **Verified**
  (2026-12-04). The scripts in `Scripts\` may still point at the old path, so
  recreate the venv rather than trust it (**Inferred**).
- The venv contains Windows-only extras pulled in by `meshtastic` (`bleak`,
  `winrt-*`): meshtastic 2.7.11, requests 2.34.2, tzdata 2026.6. **Verified**
  (`pip list`, 2026-12-04).
- Ruff, mypy, uv and pytest aren't installed on this workstation's PATH or in
  the venv. **Verified** (2026-12-04).
- Running a live broadcast needs Linux, `gpsd` and a radio; on Windows,
  `ozo_meshtastic_tw.py --config config.json --dry-run` from an interactive
  terminal exercises the message builder, falling back to the system clock.
  **Inferred** from the code and README; not run.

## Architecture and key facts

- Two Python files: `ozo_meshtastic_tw.py` (about 1,400 lines: config
  loading and validation, retry, gpsd reader, NWS client, sun and moon
  calculations, message builder, scheduler, radio sender, service loop and the
  `--once`, `--dry-run` and `--check` modes) and `check_radios.py` (GPS and
  LoRa checks, imported by `--check` and run by `install.sh`). **Verified**
  (read in full).
- Dependencies: `requirements.txt` lists `meshtastic>=2.3`, `requests>=2.31`,
  `tzdata>=2024.1`, lower bounds only. There's no `pyproject.toml`, lock or
  constraints file, and no `requires-python`. **Verified**.
- Deployment: `install.sh` (Debian, run with sudo) installs `python3`,
  `python3-venv` and `gpsd` with apt, creates system user `ozo-meshtastic`,
  copies the two scripts to `/opt/ozo-meshtastic-tw`, builds a venv there,
  installs the config to `/etc/ozo-meshtastic-tw/config.json` (root-owned,
  mode 0640), runs `check_radios.py` as the service user and only then
  installs and enables the unit. The unit runs the venv's own interpreter.
  **Verified** (read in full).
- The NWS `api_key` is optional and empty in `config.example.json`;
  `config.json` is gitignored. No secrets are in tracked files. **Verified**
  (grep for `api_key`, `token`, `password`, 2026-12-04).
- The service keeps `last_sent.json` in systemd's `StateDirectory` to skip a
  broadcast if one was sent within `schedule.min_interval_seconds` (a guard
  against restart loops). **Verified** (read `state_path`, `broadcast_once`).
- Comments and docstrings follow the OZO house style (DESCRIPTION,
  PARAMETERS, RETURNS, RAISES blocks, and a comment before each step).
  **Verified** (read in full).

## Licence

- The project is GPL version 2 (`LICENSE`, README "License"); the README
  doesn't say "or later". The `meshtastic` package declares
  `License: GPL-3.0-only` in its metadata. GPL-2.0-only and GPL-3.0-only are
  generally considered incompatible when combined into one program, so this
  needs Lawra's review. **Verified** (the licence strings); **Inferred** (that
  it's a problem).

## Pitfalls and fixes

- Config validation doesn't check `schedule.times` entries. A bad value such
  as `"7:00am"` or `"25:00"` passes `load_config` and then raises in
  `next_run`, which the service loop calls outside its `try`, so the service
  exits and systemd restarts it every 30 seconds. **Inferred** from reading
  `load_config` and `main`; not run.
- Shell scripts must keep LF line endings (README "Development notes").
  **Verified** (stated in the README).

## Developed expertise

- The radio send path waits `post_send_delay_seconds` (default 5) after
  submitting before closing the interface, because closing too early delayed
  delivery on a Seeed XIAO nRF52840 kit. **Verified** (README tested-hardware
  table and the tests in `tests/test_send_messages.py`).
- The Waveshare SX1262 LoRa/GNSS HAT is recorded in the README as unsuitable:
  messages of 80 characters or more didn't reach a second node. **Verified**
  (README).

## Hypotheses to test

- Raspberry Pi OS on Debian Trixie ships Python 3.13, so the code must stay
  compatible with 3.13 while development runs 3.14. **Hypothesis**: check with
  `python3 --version` on the Pi, and set `requires-python` accordingly.
- `meshtastic` may call `sys.exit` on some failures, which is why
  `check_radios.run_checks` catches `SystemExit`. **Hypothesis**: check the
  meshtastic source at the pinned version.
