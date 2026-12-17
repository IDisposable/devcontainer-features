# Dev container features

Personal [dev container features](https://containers.dev/implementors/features/),
published to `ghcr.io/idisposable/devcontainer-features/<id>`.

| Feature | Reference | Purpose |
|---|---|---|
| [claude-wsl-profile](src/claude-wsl-profile) | `ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1` | Windows profile's `.claude` folder at its WSL path, so `~/.claude` symlinks into it resolve |

## Using a feature

In a project's `devcontainer.json`:

```json
"features": {
    "ghcr.io/idisposable/devcontainer-features/<id>:1": {}
}
```

Or in every container, from VS Code user settings:

```json
"dev.containers.defaultFeatures": {
    "ghcr.io/idisposable/devcontainer-features/<id>:1": {}
}
```

Each feature's README lists its setup and options.

## Adding a feature

1. Create `src/<id>/` with `devcontainer-feature.json` (its `id` matches
   the folder name), an executable `install.sh`, and a `README.md`.
2. Add a row to the table above.
3. Push to `main`. The release workflow publishes every feature under
   `src/` whose version isn't published yet.

Bump `version` in `devcontainer-feature.json` on every change: minor
or patch keeps `:1` references current, major means users have to
change their reference.
