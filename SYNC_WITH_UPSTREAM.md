# Syncing with Latest Godot (Upstream)

These steps pull the latest Godot source into this repo while preserving all Traits changes.

## 1. Ensure clean working tree

```bash
git status
# Commit or stash any uncommitted changes before proceeding
```

## 2. Add upstream remote (first time only)

```bash
git remote add upstream https://github.com/godotengine/godot.git
```

## 3. Fetch latest from upstream

```bash
git fetch upstream
```

## 4. Merge upstream/master into your branch

```bash
git merge upstream/master
```

## 5. Resolve merge conflicts (if any)

- Open each conflicted file in VS Code — conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) will be highlighted.
- For each conflict, choose:
  - **Accept Current Change** — keep your Traits code
  - **Accept Incoming Change** — take the new upstream Godot code
  - **Manual** — combine both
- After resolving all conflicts in a file:
  ```bash
  git add <file>
  ```
- When all conflicts are resolved:
  ```bash
  git merge --continue
  ```

## 6. Compile and test

```bash
scons platform=windows
```

## 7. Push to your repo

```bash
git push origin master
```
