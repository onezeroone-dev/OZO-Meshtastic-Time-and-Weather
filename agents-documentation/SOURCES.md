# Sources

| Source | Accessed | What it established | Status |
|---|---|---|---|
| [Project README](../README.md) | 2026-12-04 | Purpose, hardware tested, install layout, test command, security notes, licence (GPL version 2) | Current |
| [ozo_meshtastic_tw.py](../ozo_meshtastic_tw.py), [check_radios.py](../check_radios.py) | 2026-12-04 | Architecture and behaviour (read in full) | Current |
| [install.sh](../install.sh), [uninstall.sh](../uninstall.sh), [systemd unit](../systemd/ozo-meshtastic-tw.service) | 2026-12-04 | Deployment: `/opt` venv, `/etc` config, service user and groups | Current |
| [tests/](../tests/) | 2026-12-04 | Existing 8-test unittest suite and what it covers | Current |
| `Lib/site-packages/meshtastic-2.7.11.dist-info/METADATA` (local, untracked) | 2026-12-04 | meshtastic is `GPL-3.0-only` | Current |
| [PEP 668](https://peps.python.org/pep-0668/) | 2026-12-04 | Externally managed system Pythons; why the service must use its own venv (cited from the team standard, not re-read) | Current |
| [Python version status](https://devguide.python.org/versions/) | 2026-12-04 | Where to check supported versions before setting `requires-python` (not yet consulted for this project) | Current |
