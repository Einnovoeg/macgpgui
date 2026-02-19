# Wiki

This file is the local wiki index for the repository.

## Pages

- Project overview: `README.md`
- License and attribution: `docs/LICENSE_INFORMATION.md`
- User guide: `docs/USER_GUIDE.md`
- Plugin system design notes: `docs/YAML_PLUGIN_SYSTEM_PLAN.md`

## Architecture Summary

- `main.py`: App bootstrap and top-level UI orchestration
- `src/controllers/`: Controller layer
- `src/services/`: Service and integration layer
- `src/views/`: Dialogs, widgets, and UI components
- `src/plugins/yaml/`: YAML plugin parser, schema, UI, and workflow runtime

## Build and Release

- Build commands: `Makefile`
- Platform scripts: `build_scripts/`
- Spec files: `linux.spec`, `macos.spec`, `windows.spec`, `base.spec`

## Maintenance Checklist

1. Run tests before release.
2. Verify platform build outputs.
3. Review `docs/LICENSE_INFORMATION.md` for compliance.
4. Publish signed release artifacts where applicable.
5. Update changelog/release notes.

## Support

- https://buymeacoffee.com/einnovoeg
