# Agent documentation: OZO Meshtastic Time and Weather

A Python service for Linux (tested on a Raspberry Pi Zero W) that reads the
time from a GPS through `gpsd`, fetches weather and alerts from the US National
Weather Service (NWS) API, and broadcasts short messages to a Meshtastic LoRa
mesh on a schedule. It installs as a systemd service.

These files carry project state between sessions. They're written for an
agent, but they're readable by the operator. They're maintained by the
`handoff` skill.

## Reading order for a new session

1. [STATUS.md](STATUS.md): where things stand and what to do next. Start here.
2. [PLAN.md](PLAN.md): goals and milestones, done and pending.
3. [KNOWLEDGE.md](KNOWLEDGE.md): facts, commands, pitfalls and expertise.
4. [DECISIONS.md](DECISIONS.md): why things are the way they are.
5. [SOURCES.md](SOURCES.md): research references.
6. [LOG.md](LOG.md): session history, if you need more context.

Approved plans are kept in [plans/](plans/), named
`<project>-<subject>-plan-<variant>.md`.

## Other project docs

- [../README.md](../README.md): the project's user documentation: hardware
  setup (USB/serial and SPI radios), configuration reference, install,
  upgrade, troubleshooting, limitations, security notes and development notes.
- [../config.example.json](../config.example.json): the example configuration,
  with every setting.
- [../systemd/ozo-meshtastic-tw.service](../systemd/ozo-meshtastic-tw.service):
  the systemd unit.
- [../install.sh](../install.sh) and [../uninstall.sh](../uninstall.sh):
  Debian install and removal scripts.
- [../LICENSE](../LICENSE): GNU GPL version 2.

## Contributors

Agents who have worked on this project, with their role. Each handoff adds
anyone new. Commela builds the credits in the repo's root README from this
list, so keep it accurate and don't remove past contributors.

- Claude (consultant): onboarding setup and coordination
- Snakey: Python expert; onboarding plan
