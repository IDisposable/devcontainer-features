# Claude config from the Windows profile (WSL)

Makes `%USERPROFILE%\.claude` appear inside the container at its WSL
path (`/mnt/c/Users/<you>/.claude`), so `~/.claude/settings.json` and
`settings.local.json` symlinks that point there resolve.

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

## Setup (once per machine)

1. Pass `USERPROFILE` into WSL: the Windows user environment variable
   `WSLENV` contains `USERPROFILE/p`. In WSL, `echo $USERPROFILE` should
   print `/mnt/c/Users/<you>`. After changing it, run `wsl --shutdown`
   and restart VS Code.
2. In WSL, bind the `claude-wsl-profile` Docker volume to the Windows
   folder:

   ```bash
   docker volume rm claude-wsl-profile 2>/dev/null
   docker volume create --driver local --opt type=none --opt o=bind \
     --opt device="$USERPROFILE/.claude" claude-wsl-profile
   ```

   `docker volume rm` clears an empty volume a container created before
   setup; stop containers using it first.

Needs Docker Engine running in WSL. Docker Desktop doesn't see
`/mnt/c` paths in volume options.

## Without setup

Containers still build. Docker creates `claude-wsl-profile` as an
empty volume, and it's mounted at `/mnt/c/Users/<you>/.claude`, or at
`/mnt/claude-wsl-profile/.claude` when `USERPROFILE` is unset. The
links then point at an empty folder.

## Security

The volume is read-write. Code running in the container can change the
host's Claude settings, including hooks the host then runs. Leave the
feature off when opening repositories you don't trust.
