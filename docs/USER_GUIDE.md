# User Guide

## 1. Install

### From Source

```bash
git clone https://github.com/einnovoeg/macgpgui.git
cd macgpgui
python -m venv venv
source venv/bin/activate          # Linux/macOS
venv\\Scripts\\activate             # Windows
pip install -r requirements.txt   # Linux/macOS
pip install -r requirements-win.txt  # Windows
python main.py
```

## 2. Basic Workflow

1. Connect a supported smart-card reader.
2. Start the app.
3. Select a reader from `Readers` menu if multiple are available.
4. Present a card/tag.
5. Use Installed/Available lists to manage applets.

## 3. Key Management

- `Tags` menu allows setting names and keys for known cards.
- Use secure storage in `File -> Settings` to protect saved keys.
- Invalid key retries can lock cards; verify keys before writing.

## 4. Plugin Workflow

- Open `File -> Create Plugin...` for the YAML plugin designer.
- Import/export plugin YAML from settings.
- Press `F4` to force plugin refresh.

## 5. Backup and Restore

- Open `File -> Settings`.
- Use storage backup/restore controls.
- Choose password or GPG encryption mode based on your environment.

## 6. Shortcuts

- `F1`: Help
- `F4`: Force refresh plugins

## 7. Support

Support development at:

- https://buymeacoffee.com/einnovoeg
