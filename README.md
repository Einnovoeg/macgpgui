# macGPGUI

macGPGUI is a cross-platform desktop app for managing JavaCard applets through [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro).

## Highlights

- Smart card reader detection and card inspection
- Install, uninstall, and manage CAP applets
- YAML plugin system with visual plugin designer
- Secure storage for card keys
- Backup and restore for encrypted key storage

## Project Links

- Repository: [github.com/einnovoeg/macgpgui](https://github.com/einnovoeg/macgpgui)
- Buy Me a Coffee: [buymeacoffee.com/einnovoeg](https://buymeacoffee.com/einnovoeg)

## Credits and License

This project depends on and integrates other open-source software. Distribution and usage must comply with all applicable upstream licenses.

- This repository license: see `LICENSE.md`
- Third-party license and attribution notes: `docs/LICENSE_INFORMATION.md`
- Core upstream tool: [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro) by Martin Paljak

## Quick Start

### Requirements

- Python 3.9+ (Linux/macOS)
- Python 3.9 (Windows; PyQt5 wheel compatibility)
- Java runtime (for `gp.jar`)

### Run from Source

```bash
git clone https://github.com/einnovoeg/macgpgui.git
cd macgpgui
python -m venv venv
source venv/bin/activate          # Linux/macOS
venv\Scripts\activate             # Windows
pip install -r requirements.txt   # Linux/macOS
pip install -r requirements-win.txt  # Windows
python main.py
```

## Build

```bash
make help
make macos
make linux
make windows
```

## Documentation

- User Guide: `docs/USER_GUIDE.md`
- Wiki: `docs/WIKI.md`
- Plugin architecture plan: `docs/YAML_PLUGIN_SYSTEM_PLAN.md`

## Security Note

Changing smart-card keys can permanently lock cards when done incorrectly. Use known-good keys and validate operations carefully.
