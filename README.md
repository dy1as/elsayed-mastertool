# ElSayed Mastertool — Releases

This repository hosts official releases of **ElSayed Mastertool** and the auto-update feed consumed by the app.

> Main source code lives in a separate private repository. This repo only distributes the compiled `.exe` and release notes.

## Download

Latest Windows build:
**[Download ElSayed-Mastertool.exe](https://github.com/dy1as/elsayed-mastertool/releases/latest)**

Once installed, future updates are delivered automatically inside the app.

## Auto-update feed

The app checks this URL on launch and every 10 minutes while running:

```
https://github.com/dy1as/elsayed-mastertool/releases/latest/download/latest.json
```

### `latest.json` schema

```json
{
  "version": "1.3.0",
  "released_at": "2026-12-20T10:00:00Z",
  "exe_url": "https://github.com/dy1as/elsayed-mastertool/releases/download/v1.3.0/ElSayed-Mastertool.exe",
  "exe_size": 48234123,
  "sha256": "abc123...",
  "mandatory": false,
  "notes_md": "### New\n- ...\n\n### Fixed\n- ..."
}
```

| Field | Type | Notes |
|---|---|---|
| `version` | string | Semver, no `v` prefix |
| `released_at` | ISO-8601 | UTC |
| `exe_url` | string | Direct download URL for the `.exe` |
| `exe_size` | integer | Bytes |
| `sha256` | string | SHA-256 of the exe, lowercase hex |
| `mandatory` | boolean | `true` hides the **Later** button in the update modal |
| `notes_md` | string | Markdown changelog shown in the update modal |

## Publishing a new release

1. Build: `build_nuitka.bat` → produces `build\ElSayed-Mastertool.exe`.
2. Compute `sha256` and file size.
3. Create a new git tag `vX.Y.Z` in the source repo and push.
4. On this releases repo, create a new release with tag `vX.Y.Z` and upload:
   - `ElSayed-Mastertool.exe`
   - `latest.json` (built from the fields above)
5. The CI workflow in `.github/workflows/release.yml` (added later) will automate steps 2–4.
