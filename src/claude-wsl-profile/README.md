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
2. In WSL, create the `claude-wsl-profile` Docker volume bound to the
   Windows folder, then check it:

   ```bash
   docker volume create --driver local --opt type=none --opt o=bind \
     --opt device="$USERPROFILE/.claude" claude-wsl-profile
   docker volume inspect claude-wsl-profile --format '{{.Options.device}}'
   ```

   The second command should print `/mnt/c/Users/<you>/.claude`. If it
   prints nothing, see [Troubleshooting](#troubleshooting).

Needs Docker Engine running in WSL. Docker Desktop doesn't see
`/mnt/c` paths in volume options.

## Without setup

Containers still build. Docker creates `claude-wsl-profile` as an
empty volume, and it's mounted at `/mnt/c/Users/<you>/.claude`, or at
`/mnt/claude-wsl-profile/.claude` when `USERPROFILE` is unset. The
links then point at an empty folder.

## Troubleshooting

### The volume check prints nothing, or the container's `.claude` is empty

A container built with this feature before setup made
`claude-wsl-profile` as a plain empty volume. Running
`docker volume create` again on an existing volume succeeds without
changing it, so it stays empty.

The empty volume holds nothing of yours. Recreate it:

1. Find the containers using it, and stop and remove them (rebuilding
   recreates them):

   ```bash
   docker ps -a --filter volume=claude-wsl-profile
   ```

2. Remove the empty volume, after confirming it has no `device`:

   ```bash
   docker volume inspect claude-wsl-profile --format '{{.Options}}'   # expect map[]
   docker volume rm claude-wsl-profile
   ```

3. Run setup step 2 again.

Removing the volume never touches the Windows folder; a bound volume
only points at it.

### `echo $USERPROFILE` prints nothing in WSL

`WSLENV` is missing `USERPROFILE/p`, or WSL hasn't restarted since it
was added. Fix it as in setup step 1, then `wsl --shutdown`.

## Security

The volume is read-write. Code running in the container can change the
host's Claude settings, including hooks the host then runs. Leave the
feature off when opening repositories you don't trust.
