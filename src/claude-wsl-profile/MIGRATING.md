# Migrating to claude-wsl-profile

Do all commands in WSL unless a step says PowerShell.

- [1. Back up and find split copies](#1-back-up-and-find-split-copies)
- [2. Claude work kept inside an old devcontainer](#2-claude-work-kept-inside-an-old-devcontainer)
- [3. From a repository feature line to the user default](#3-from-a-repository-feature-line-to-the-user-default)

## 1. Back up and find split copies

Do this before setup, also when you never used this feature.

**What can go wrong.** If `~/.claude` has links into the Windows
`.claude`, the links point to nothing in a container without this
feature. Claude Code cannot save settings there. A tool that saves by
writing a new file and renaming it over the old one replaces the link
with a plain file. Then WSL and Windows each have a different copy.

1. Back up both folders to the Windows profile:

   ```bash
   ts=$(date +%Y%m%d-%H%M%S)
   mkdir -p "$USERPROFILE/claude-backups"
   tar -czf "$USERPROFILE/claude-backups/wsl-claude-$ts.tar.gz" -C ~ .claude .claude.json
   tar -czf "$USERPROFILE/claude-backups/windows-claude-$ts.tar.gz" -C "$USERPROFILE" .claude
   ```

   Links are stored as links. To restore, extract in WSL, not Windows.
   The archives include `.credentials.json`, your Claude login. Do not
   share or sync them.
2. List the links from `~/.claude` to other places:

   ```bash
   find ~/.claude -maxdepth 1 -type l -printf '%p -> %l\n'
   ```

   If no link goes into `/mnt/c/`, you do not need this feature. It
   does no harm if you add it.
3. Find names that are plain files or folders in `~/.claude` and also
   exist in the Windows `.claude`:

   ```bash
   find "$USERPROFILE/.claude" -mindepth 1 -maxdepth 1 -printf '%f\n' | while read -r n; do
     [ -e "$HOME/.claude/$n" ] && [ ! -L "$HOME/.claude/$n" ] && echo "two copies: $n"
   done
   ```

   For each `two copies` line, compare the two copies and merge them by
   hand, for example with `diff -ru ~/.claude/<name> "$USERPROFILE/.claude/<name>"`.
   Then, if the name must be shared, move the WSL copy away and link
   it:

   ```bash
   mv ~/.claude/<name> ~/.claude/<name>.wsl-old
   ln -s "$USERPROFILE/.claude/<name>" ~/.claude/<name>
   ```

   Names that are WSL-only, for example `projects` or `plugins`, can
   stay as two copies.

## 2. Claude work kept inside an old devcontainer

Use this when a project's devcontainer did not mount `~/.claude` from
WSL. Then Claude Code kept its state inside the container: sessions,
project memory, todos, and per-project settings in `~/.claude.json`.
A rebuild deletes the container, and that state with it.

**Do these steps before you rebuild**, while the old container exists.
It can be stopped. Copy the state out first, then add the mounts, then
merge.

1. Find the container. The last column is the project folder:

   ```bash
   docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Label "devcontainer.local_folder"}}'
   ```

2. Find the user that Claude Code ran as. Its home is
   `/home/<user>`, or `/root` for `root`:

   ```bash
   c=<container name>
   docker inspect "$c" --format '{{index .Config.Labels "devcontainer.metadata"}}' | grep -o '"remoteUser":"[^"]*"' | tail -1
   ```

3. Check how `.claude` was stored:

   ```bash
   docker inspect "$c" --format '{{range .Mounts}}{{.Type}} {{if .Name}}{{.Name}}{{else}}{{.Source}}{{end}} -> {{.Destination}}{{"\n"}}{{end}}' | grep claude
   ```

   - A `bind` line from your WSL home: the state is already in WSL.
     Nothing to migrate.
   - A `volume` line: the state survives a rebuild, but a new setup
     does not use it. Continue.
   - No line: the state is only in the container. Continue.

4. Copy the state out. `docker cp` also works on a stopped container:

   ```bash
   h=/home/<user>
   mkdir -p ~/claude-import/"$c"
   docker cp "$c:$h/.claude" ~/claude-import/"$c"/
   docker cp "$c:$h/.claude.json" ~/claude-import/"$c"/   # can be missing
   tar -czf "$USERPROFILE/claude-backups/container-$c-$(date +%Y%m%d-%H%M%S).tar.gz" -C ~/claude-import "$c"
   ```

5. Make the project mount `~/.claude` and `~/.claude.json` from WSL.
   Add the mounts to its `devcontainer.json`, or add the
   `ghcr.io/rafaelkallis/devcontainer-features/claude-code-mounts:1`
   feature. Then rebuild.

6. Merge the copied state into `~/.claude` in WSL. `cp -rn` copies new
   files and keeps the files you have. Ignore its exit status:

   ```bash
   src=~/claude-import/"$c"/.claude
   for d in projects sessions file-history todos plans skills; do
     [ -d "$src/$d" ] && mkdir -p ~/.claude/"$d" && cp -rn "$src/$d/." ~/.claude/"$d"/
   done
   cat "$src/history.jsonl" >> ~/.claude/history.jsonl 2>/dev/null
   ```

   List the files that are different in both places, and merge them by
   hand. Project memory (`projects/*/memory/`) is the usual case:

   ```bash
   diff -rq "$src/projects" ~/.claude/projects | grep differ
   ```

   Do not copy these. Use your WSL copies, or merge by hand:

   - `.credentials.json`: log in again if necessary.
   - `settings.json`, `settings.local.json`, `CLAUDE.md`: merge by hand.
   - `plugins`: install the plugins again.
   - `~/.claude.json`: it holds MCP servers and per-project settings.
     Copy what you need from the `projects` entry of the old file.

   Claude Code names each project folder from the workspace path in
   the container. For example, `/workspaces/my-repo` gives
   `-workspaces-my-repo`. Keep the same workspace path, and Claude Code
   finds the old sessions and memory. Check with `/resume`.

7. When you see the old sessions and memory, delete
   `~/claude-import/<container name>`. It holds your login token. The
   archive in `claude-backups` stays.

## 3. From a repository feature line to the user default

Use this when a repository lists this feature in its own
`devcontainer.json`, and you want it in all containers from your
VS Code user settings. Do one repository first. Do the others only
after it works.

1. Make sure that the feature works in that repository now. Do the
   [Check](README.md#check).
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
   [Check](README.md#check) again.
5. Commit the `devcontainer.json` change. Other contributors see no
   change, because the feature never gave them a working mount.

For more repositories, do steps 3 to 5 only.

To roll back, put the line back in `devcontainer.json`, or remove the
user setting, and rebuild. The volume and the Windows folder do not
change.
