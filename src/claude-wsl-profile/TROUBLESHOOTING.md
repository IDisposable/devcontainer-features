# Troubleshooting claude-wsl-profile

## The volume check prints nothing, or the container's `.claude` is empty

A container built with this feature before setup made
`claude-wsl-profile` as a plain Docker volume. Running
`docker volume create` again on an existing volume succeeds without
changing it.

The plain volume can hold data. Until setup, the links in `~/.claude`
point into it, so a container can save settings there. Save its
contents before you remove it:

1. Find the containers using it, and stop and remove them (rebuilding
   recreates them):

   ```bash
   docker ps -a --filter volume=claude-wsl-profile
   ```

2. Make sure that it is the plain volume, then look inside it:

   ```bash
   docker volume inspect claude-wsl-profile --format '{{.Options}}'   # expect map[]
   docker run --rm -v claude-wsl-profile:/v:ro busybox ls -la /v
   ```

   If it shows files, copy them to the Windows profile:

   ```bash
   mkdir -p "$USERPROFILE/claude-backups"
   docker run --rm -v claude-wsl-profile:/v:ro -v "$USERPROFILE/claude-backups":/out busybox \
     tar -czf "/out/claude-wsl-profile-volume-$(date +%Y%m%d-%H%M%S).tar.gz" -C /v .
   ```

   Merge what you need into `$USERPROFILE/.claude` by hand.

3. Remove the plain volume, and do setup step 2 in the
   [README](README.md#setup) again:

   ```bash
   docker volume rm claude-wsl-profile
   ```

Removing a bound volume never touches the Windows folder. It only
points at it.

## `echo $USERPROFILE` prints nothing in WSL

Check the saved value in PowerShell:

```powershell
[Environment]::GetEnvironmentVariable('WSLENV', 'User')
```

- `USERPROFILE/p` missing: do setup step 1 in the
  [README](README.md#setup).
- Present: WSL or the window you checked from started before it was
  added. Close all VS Code windows, run `wsl --shutdown`, and check
  again from a new PowerShell window.

## The container does not start: bind source path does not exist

Version 1.0.0 used a bind mount, which fails when `USERPROFILE` is not
set. Use version 1.1.0 or later. With a `:1` reference, rebuild to get
it.
