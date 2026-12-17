# Claude config from the Windows profile (WSL)

Mounts `%USERPROFILE%\.claude` into the container at the same WSL path
(`/mnt/c/Users/<you>/.claude`), so `~/.claude/settings.json` and
`settings.local.json` symlinks that point there resolve inside the
container.

```json
"features": {
    "ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1": {}
}
```

Or for every container, in VS Code user settings:

```json
"dev.containers.defaultFeatures": {
    "ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1": {}
}
```

## Requirements

- VS Code opening the container from WSL.
- `USERPROFILE` passed into WSL: Windows user environment variable
  `WSLENV` contains `USERPROFILE/p`. In WSL, `echo $USERPROFILE` should
  print `/mnt/c/Users/<you>`.

Without `USERPROFILE` the mount source is `/.claude`, which doesn't
exist, and Docker refuses to create the container.

## Security

The mount is read-write. Code running in the container can change the
host's Claude settings, including hooks the host then runs. Leave the
feature off when opening repositories you don't trust.
