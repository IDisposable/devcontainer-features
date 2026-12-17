# Claude config from the Windows profile (WSL)

Makes `%USERPROFILE%\.claude` appear inside the container at its WSL
path (`/mnt/c/Users/<you>/.claude`), so `~/.claude` links that point
there resolve.

## Quickstart

1. **Used Claude Code in a devcontainer before, or have links from
   `~/.claude` into Windows?** Do [MIGRATING.md](MIGRATING.md) steps 1
   and 2 first, so you do not lose anything.
2. **PowerShell:** check that WSL gets `USERPROFILE`:

   ```powershell
   wsl -e sh -c 'echo $USERPROFILE'    # expect /mnt/c/Users/<you>
   ```

   If it prints nothing, do [Setup](#setup) step 1.
3. **WSL:** bind the volume to the Windows folder, and check it:

   ```bash
   docker volume create --driver local --opt type=none --opt o=bind \
     --opt device="$USERPROFILE/.claude" claude-wsl-profile
   docker volume inspect claude-wsl-profile --format '{{.Options.device}}'   # expect /mnt/c/Users/<you>/.claude
   ```

4. **VS Code:** run **Preferences: Open User Settings (JSON)** and add:

   ```json
   "dev.containers.defaultFeatures": {
       "ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1": {}
   }
   ```

5. Rebuild the container, then do the [Check](#check).

Problems: [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Use

For all containers, use the user setting in Quickstart step 4. For one
repository, add the feature to its `devcontainer.json`:

```json
"features": {
    "ghcr.io/idisposable/devcontainer-features/claude-wsl-profile:1": {}
}
```

To move from a repository line to the user setting, see
[MIGRATING.md](MIGRATING.md) step 3.

## Setup

Do this once per machine. It needs Docker Engine running in WSL.
Docker Desktop does not see `/mnt/c` paths in volume options.

1. Pass `USERPROFILE` into WSL. Windows shares a variable with WSL when
   its name is in the Windows `WSLENV` variable. The `/p` suffix
   converts the path from `C:\Users\<you>` to `/mnt/c/Users/<you>`.

   In **PowerShell on Windows** (not WSL; no admin needed), add
   `USERPROFILE/p` to your user-level `WSLENV`, and keep the entries
   that are there. Running it twice changes nothing:

   ```powershell
   $cur = [Environment]::GetEnvironmentVariable('WSLENV', 'User')
   $parts = @($cur -split ':' | Where-Object { $_ })
   if ($parts -notcontains 'USERPROFILE/p') {
       [Environment]::SetEnvironmentVariable('WSLENV', (($parts + 'USERPROFILE/p') -join ':'), 'User')
   }
   [Environment]::GetEnvironmentVariable('WSLENV', 'User')
   ```

   Close every VS Code window, then restart WSL. Programs only see the
   new value when they start:

   ```powershell
   wsl --shutdown
   ```

   Check from a **new** PowerShell window:

   ```powershell
   wsl -e sh -c 'echo $USERPROFILE'    # expect /mnt/c/Users/<you>
   ```

   Do not use `setx WSLENV "%WSLENV%:USERPROFILE/p"`. It saves the
   current window's `WSLENV`, which can include entries that Windows
   Terminal adds for its own sessions, and it truncates at 1024
   characters.
2. In WSL, create the `claude-wsl-profile` Docker volume bound to the
   Windows folder, then check it:

   ```bash
   docker volume create --driver local --opt type=none --opt o=bind \
     --opt device="$USERPROFILE/.claude" claude-wsl-profile
   docker volume inspect claude-wsl-profile --format '{{.Options.device}}'
   ```

   The second command must print `/mnt/c/Users/<you>/.claude`. If it
   prints nothing, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Check

In the container:

```bash
ls -lL ~/.claude/settings.json       # the Windows file, not "No such file"
mount | grep '/mnt/c/Users/'         # one line: type 9p, path=C:\
```

## Without setup

Containers still build. Docker creates `claude-wsl-profile` as an
empty volume, and mounts it at `/mnt/c/Users/<you>/.claude`, or at
`/mnt/claude-wsl-profile/.claude` when `USERPROFILE` is not set. The
links then point at an empty folder. A container can save settings
into that volume. Before you remove it, see
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Security

The volume is read-write. Code running in the container can change the
host's Claude settings, including hooks the host then runs. Do not use
the feature when you open repositories that you do not trust.
