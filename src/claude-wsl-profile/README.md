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

1. Pass `USERPROFILE` into WSL. Windows shares a variable with WSL when
   its name is in the Windows `WSLENV` variable. The `/p` suffix
   converts the path from `C:\Users\<you>` to `/mnt/c/Users/<you>`.

   In **PowerShell on Windows** (not WSL; no admin needed), add
   `USERPROFILE/p` to your user-level `WSLENV`, keeping any entries
   already there. Running it twice changes nothing:

   ```powershell
   $cur = [Environment]::GetEnvironmentVariable('WSLENV', 'User')
   $parts = @($cur -split ':' | Where-Object { $_ })
   if ($parts -notcontains 'USERPROFILE/p') {
       [Environment]::SetEnvironmentVariable('WSLENV', (($parts + 'USERPROFILE/p') -join ':'), 'User')
   }
   [Environment]::GetEnvironmentVariable('WSLENV', 'User')
   ```

   Then restart WSL and every VS Code window, since programs only see
   the new value when they start:

   ```powershell
   wsl --shutdown
   ```

   Check from a **new** PowerShell window:

   ```powershell
   wsl -e sh -c 'echo $USERPROFILE'    # expect /mnt/c/Users/<you>
   ```

   Avoid `setx WSLENV "%WSLENV%:USERPROFILE/p"`: it saves the current
   window's `WSLENV`, which can include entries Windows Terminal adds
   for its own sessions, and it truncates at 1024 characters.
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

## Check

In the container:

```bash
ls -lL ~/.claude/settings.json       # the Windows file, not "No such file"
mount | grep '/mnt/c/Users/'         # one line: type 9p, path=C:\
```

## Migrating a repository to the user-level default

Use this when a repository lists this feature in its own
`devcontainer.json`, and you want it in all containers from your
VS Code user settings. Do one repository first. Do the others only
after it works.

1. Make sure that the feature works in that repository now. Do the
   [Check](#check).
2. Add the default. In VS Code, run **Preferences: Open User Settings
   (JSON)** and add:

   ```json
   "dev.containers.defaultFeatures": {
       "ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1": {}
   }
   ```

   If `dev.containers.defaultFeatures` exists, add the line to it. Do
   not make a second key.
3. In the repository's `devcontainer.json`, remove the
   `claude-wsl-profile` line and its comment. Do not remove the
   repository's own `~/.claude` and `~/.claude.json` mounts. This
   feature does not replace them.
4. Run **Dev Containers: Rebuild Container**, then do the
   [Check](#check) again.
5. Commit the `devcontainer.json` change. Other contributors see no
   change, because the feature never gave them a working mount.

For more repositories, do steps 3 to 5 only.

To roll back, put the line back in `devcontainer.json`, or remove the
user setting, and rebuild. The volume and the Windows folder do not
change.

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

Check the saved value in PowerShell:

```powershell
[Environment]::GetEnvironmentVariable('WSLENV', 'User')
```

- `USERPROFILE/p` missing: run setup step 1.
- Present: WSL or the window you checked from started before it was
  added. Close all VS Code windows, run `wsl --shutdown`, and check
  again from a new PowerShell window.

## Security

The volume is read-write. Code running in the container can change the
host's Claude settings, including hooks the host then runs. Leave the
feature off when opening repositories you don't trust.
