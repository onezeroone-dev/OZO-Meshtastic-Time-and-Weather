# Plan

## Goal

Bring OZO Meshtastic Time and Weather up to the team's quality bar without
breaking existing installs: the code is understood and reviewed, its comments
and docs are accurate and readable, the environment and dependencies are
defined and reproducible, and an automated test suite covers the main
behaviour with the radio, GPS and NWS API mocked.

## Milestones

Legend: `[x]` done · `[~]` in progress · `[ ]` pending · `[-]` dropped

- [~] **M1: Understand the project**: read the code, scripts, unit file,
  tests and README; record what it does in KNOWLEDGE.md. Initial read done
  2026-12-04 by Snakey; awaiting the human's review of the plan. Plan:
  [plans/ozo-meshtastic-time-and-weather-onboarding-plan-1.md](plans/ozo-meshtastic-time-and-weather-onboarding-plan-1.md)
  (part A).
- [ ] **M2: Initial code review**: Snakey reviews the Python (Ruff, typing,
  dependency management, the in-repo venv, secrets), grouped as must fix,
  should fix and consider. Linny reviews the systemd unit and install scripts;
  PaulBlart the API key and deployment security. Plan part B.
- [ ] **M3: Comments and documentation pass with Commela**: comments match
  the OZO house style and the code; the README is accurate after M2, has a
  test command that works, and has a credits section. Plan part C.
- [ ] **M4: Automated test suite**: extend the existing 8-test suite into a
  pytest suite that covers configuration, scheduling, message building, NWS
  handling, GPS parsing and the radio checks, all mocked. Plan part D.

## Plan variants

| Plan file | Status | Notes |
|---|---|---|
| `plans/ozo-meshtastic-time-and-weather-onboarding-plan-1.md` | Draft | Written 2026-12-04 by Snakey; awaiting the human's approval |
