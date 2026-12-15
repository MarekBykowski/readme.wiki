A submodule is a separate git repository inside a directory of another one (the parent).
The parent does not store the submodule's files, only a **pointer**: the hash of one
commit of the submodule.

Example below: parent repository `parent`, with a submodule in the directory `submodule_repo`.

## After cloning
Once, or the submodules' directories stay empty (`-` in `git submodule status`):
```bash
git clone --recurse-submodules <url>       # clone + init + update in one step
git submodule update --init --recursive    # or after a plain git clone
```

## What points where
```bash
cd parent
git submodule status                 # the commit each submodule's directory is on
git ls-tree HEAD submodule_repo          # the pointer recorded in the parent's commit
git -C submodule_repo log --oneline -1   # where the submodule really is
git diff submodule_repo                  # "-Subproject commit <recorded>" / "+<in the directory>"
```

`git submodule status` output:
```
 4fc49f46... third_party/lib (4fc49f46)
+5667377... submodule_repo (heads/my-feature)
-586fb913... vendor/bar
```
- the hash and the name in brackets come from the **submodule's** repository
  (`git describe` there): `heads/my-feature` = the tip of branch `my-feature` in `submodule_repo`
- the first character compares it with the **parent's** pointer:

| Char | Meaning |
|---|---|
| ` ` (space) | the directory is on exactly the recorded pointer |
| `+` | the directory is on another commit than the pointer (not `git add`ed yet) |
| `-` | not initialised: the directory is empty |
| `U` | conflict on the pointer (merge / rebase) |

## Working in the submodule
It is an ordinary repository:
```bash
cd parent/submodule_repo
git switch my-feature          # a fresh checkout of a submodule is a "detached HEAD"
# ... edit ...
git add ... && git commit
git fetch origin
git rebase origin/main
git push -u origin my-feature
```

## Setting the pointer in the parent (submodule -> parent)
```bash
cd parent
git add submodule_repo                  # records the commit the submodule is on NOW
git commit -m "Bump submodule_repo"           # commit message for the submodule in the parent
```
Point the submodule at a given commit and update the parent:
```bash
git -C submodule_repo checkout 5667377
git add submodule_repo
git commit -m "Bump submodule_repo"
```

## The other way: the submodule to the pointer (parent -> submodule)
```bash
git submodule update submodule_repo            # checks out the recorded pointer (detached HEAD)
```
Your branch in the submodule is not touched: back to it with `git switch my-feature`.

In short:
- `git submodule update submodule_repo`: the submodule moves to the pointer
- `git add submodule_repo`: the pointer moves to the submodule

## Going back to an earlier submodule commit
Find the earlier pointer in the parent's history:
```bash
cd parent
git log -p -- submodule_repo               # "-Subproject commit <old>" / "+<new>"
```
Then either:
- **for good**: point the submodule at the old hash and commit:
  ```bash
  git -C submodule_repo checkout <old>
  git add submodule_repo
  git commit -m "Bump submodule_repo back to <old>"
  ```
  or set only the pointer, without touching the submodule (`<old>`: the full 40-char hash):
  ```bash
  git update-index --cacheinfo 160000,<old>,submodule_repo
  git commit -m "Bump submodule_repo back to <old>"
  git submodule update submodule_repo      # optional: the directory to <old> too
  ```
- **only to look** at the whole state before the change:
  ```bash
  git checkout <old-parent-commit>
  git submodule update                     # the submodule to the pointer of that commit
  # ... look / build ...
  git switch my-feature && git submodule update    # back
  ```

## Pushing: the submodule first, then the parent
Otherwise the parent points at a commit nobody else can fetch.
```bash
cd parent/submodule_repo
git push
cd ..
git push
```

## Pitfalls
- `M submodule_repo` in the parent's `git status`: the directory is on another commit than
  the pointer. `git add submodule_repo` (keep the new one) or `git submodule update` (go back).
- `m submodule_repo` / `? submodule_repo`: uncommitted or untracked files inside the submodule;
  the pointer is fine.
- A rebase or amend in the submodule changes its hashes: `git add submodule_repo` in the
  parent again afterwards, or the parent points at a commit no branch has any more.
- `fetch`/`push` in the submodule goes to an old URL (repository renamed or moved): `git submodule sync submodule_repo`
