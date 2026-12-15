A submodule is a separate git repository inside a directory of another one (the parent).
The parent does not store the submodule's files, only a **pointer**: the hash of one
commit of the submodule.

Example below: parent repository `parent`, with a submodule in the directory `submodule_repo`.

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
git commit -m "submodule_repo -> $(git -C submodule_repo rev-parse --short HEAD): what changed"
```
Fold it into an existing pointer commit instead of a new one (only before pushing):
```bash
git commit --amend --no-edit        # the pointer commit is the last one (HEAD)
git commit --fixup=<hash>           # it is an earlier one, then:
GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>
```
Point at a given commit:
```bash
git -C submodule_repo checkout 5667377 && git add submodule_repo
```

## The other way: the submodule to the pointer (parent -> submodule)
```bash
git submodule update submodule_repo            # checks out the recorded pointer (detached HEAD)
git submodule update --init --recursive    # after a fresh clone: fetch and check out all
```
Your branch in the submodule is not touched: back to it with `git switch my-feature`.

In short:
- `git submodule update submodule_repo`: the submodule moves to the pointer
- `git add submodule_repo`: the pointer moves to the submodule

## The submodule's URL
```bash
cat .gitmodules                     # url = ../submodule_repo  (relative: next to the parent's origin)
git submodule sync submodule_repo       # copies it to .git/config and to the submodule's origin
git -C submodule_repo remote -v
```

## Pushing: the submodule first, then the parent
A parent whose pointer names a commit the submodule's server does not have breaks
`git submodule update` for everyone else.
```bash
git -C submodule_repo push -u origin my-feature
git push --recurse-submodules=check -u origin my-feature   # refuses if the submodule is not pushed
```

## Pitfalls
- `M submodule_repo` in the parent's `git status`: the directory is on another commit than
  the pointer. `git add submodule_repo` (keep the new one) or `git submodule update` (go back).
- `m submodule_repo` / `? submodule_repo`: uncommitted or untracked files inside the submodule;
  the pointer is fine.
- A rebase or amend in the submodule changes its hashes: `git add submodule_repo` in the
  parent again afterwards, or the parent points at a commit no branch has any more.
- Pushed commits: only new pointer commits, no amend.
