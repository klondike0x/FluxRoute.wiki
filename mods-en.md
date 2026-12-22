# Mods in FluxRoute

FluxRoute supports user mods — external scripts and configuration files that can be enabled or disabled from the app interface.

> [!WARNING]
> A mod runs third-party code with your user's permissions. Install mods only from trusted sources and inspect `manifest.json` and the scripts before enabling one.

## Mod structure

Each mod is a separate folder in `mods/` next to the FluxRoute executable. It contains `manifest.json` and the script files.

```text
mods/
├── example-mod/
│   ├── manifest.json
│   ├── start.bat
│   └── stop.bat
└── status.json         ← created automatically and stores statuses
```

## `manifest.json`

```json
{
  "name": "Example Mod",
  "version": "1.0.0",
  "author": "klondike0x",
  "description": "Mod description",
  "dependencies": [],
  "scripts": {
    "start": "start.bat",
    "stop": "stop.bat"
  },
  "config": {}
}
```

| Field | Type | Description |
|---|---|---|
| `name` | string | Mod name |
| `version` | string | Version in SemVer format |
| `author` | string | Author |
| `description` | string | Description |
| `dependencies` | string[] | Folder names of mods that must be active before this mod starts |
| `scripts.start` | string | Start command, for example `script.bat --verbose` |
| `scripts.stop` | string | Stop command |
| `config` | object | Arbitrary mod configuration |

## Scripts

Supported script types are `.bat`, `.exe`, `.ps1`, and `.py` if Python is installed. Scripts run with the mod folder as the working directory.

- **start** runs when the mod is activated and should return exit code `0` on success.
- **stop** runs when the mod is deactivated. If it is missing, the mod is simply marked as inactive.
- Scripts may receive arguments, for example: `"start": "script.bat --verbose"`.

## Dependencies

Dependencies must be active before the mod starts. They are checked automatically during activation.

```json
{
  "dependencies": ["core-mod", "network-mod"]
}
```

## Statuses

- 🟢 **Active** — the mod is running and `start` completed successfully.
- ⚫ **Inactive** — the mod was found but is not running.
- 🔴 **Error** — an error occurred while starting or stopping.
- ⬜ **NotLoaded** — the mod has not been scanned yet.

Statuses are stored in `mods/status.json` and restored after restart.

## Example

1. Create `mods/my-mod/`.
2. Add `manifest.json` with the required metadata and scripts.
3. Add `start.bat`:

```batch
@echo off
echo Hello from My Mod!
exit /b 0
```

4. Open FluxRoute → the mods section → click **Enable**.

## Security and logging

- Install mods only from trusted sources: they execute arbitrary commands with your permissions.
- Mod actions are logged to the application log; where logs and other data are stored is described in [security](security).
- Statuses are stored in `mods/status.json`.
- **TODO (2.0.0):** document mod commands and events in the Rust core once their API is stable. Internal names and the 1.x API are not part of the 2.0.0 contract.

## Related sections

- [Known limitations](limitations)
- [Security and release verification](security)

> Русская версия: [mods](mods).
