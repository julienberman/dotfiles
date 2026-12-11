---
name: create-worktree
description: Create or open a git worktree through Herdr. Use when the user asks to create or open a worktree.
---

# Create worktree

- Operate only when `HERDR_ENV=1`. Otherwise, stop and explain that worktree orchestration must run inside Herdr.
- Before creating a worktree, check whether a worktree for this branch already exists. If it does, skip the worktree creation flow, and simply open the existing worktree.
- Do not create a duplicate checkout or session unless the user explicitly asks for one.
- Uncommitted changes should remain in the current worktree.

### Create the worktree with Herdr
- If the branch already exists:
```bash
create_json="$(
  herdr worktree create \
    --cwd "$root" \
    --branch "$branch" \
    --label "$branch" \
    --no-focus \
    --json
)"
```
- If the branch does not yet exist, prompt the user for the base branch:
```bash
create_json="$(
  herdr worktree create \
    --cwd "$root" \
    --branch "$branch" \
    --label "$branch" \
    --base "$base" \
    --no-focus \
    --json
)"
```

### Copy `.worktreeinclude` files

***Skip this step if `$root/.worktreeinclude` does not exist***

Copy files that match `.worktreeinclude` and are also gitignored. Never overwrite tracked files.

```bash
worktree_path="$(printf '%s' "$create_json" | jq -er '.result.worktree.path')"

if [ -f "$root/.worktreeinclude" ]; then
  git -C "$root" ls-files -z --others --ignored --exclude-from=.worktreeinclude |
    git -C "$root" check-ignore -z --stdin |
    tar -C "$root" --null -T - -cf - |
    tar -C "$worktree_path" -xf -
fi
```

### Start opencode in the background

- If the worktree exists but is not open:

```bash
herdr_json="$(
  herdr worktree open \
    --cwd "$root" \
    --branch "$branch" \
    --label "$branch" \
    --no-focus \
    --json
)"
```

- If `.result.already_open` is `true`, stop. The workspace is already running.

```bash
if [ "$(printf '%s' "$herdr_json" | jq -r '.result.already_open // false')" = "false" ]; then
  pane_id="$(printf '%s' "$herdr_json" | jq -er '.result.root_pane.pane_id')"
  herdr pane run "$pane_id" opencode
fi
```
