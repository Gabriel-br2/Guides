# Ideal Pipeline for Opening a Pull Request

Guide, applicable to any development branch (`FEATURE`) being merged into the main branch (`MAIN`). Adapt names and tooling (`git`/`gh`) to your project.

---

## 0. Sync the branch with main before starting

General rule: development branches should always be **ahead** of main, never behind.

```bash
git checkout FEATURE
git fetch origin
git merge origin/MAIN
# resolve trivial conflicts here, if any
git push origin FEATURE
```

This prevents the PR from carrying old divergences and makes the diff in the next step cleaner.

---

## 1. Open the PR early (as a draft)

Open the PR as soon as the branch is synced — even before cleanup is finished. This makes it easier to see the differences from the start and map out what needs to be removed.

```bash
gh pr create --base MAIN --head FEATURE \
  --title "<short description of the change>" \
  --draft \
  --body "PR in progress. Scope: <what should be included>. Will be marked ready after diff review."
```

Keeping it as a **draft** signals it's not ready for approval yet, while still being visible to the team.

To view the full diff:
```bash
git diff MAIN...FEATURE --stat
```

---

## 2. Define the scope: what should go into the PR

Not everything on the branch needs (or should) go into main. Before reviewing file by file, make the intended scope of the PR explicit — typically:

- New files/modules created specifically for this branch's purpose.
- Bug fixes or improvements to pre-existing code, **as long as they don't break usage for anyone relying on the old behavior**.

And what usually should **not** go in:
- Experimental or context-specific changes (e.g., temporary tweaks, local configs, one-off tests).
- Hardcoded values introduced into pre-existing code.
- Multiple versions/drafts of the same test or prototype — keep only the final relevant version.

| Type of change | Action |
|---|---|
| New file/module, within the branch's scope | ✅ Keep in PR |
| Fix/improvement to existing code, backward-compatible | ✅ Keep in PR |
| Change to existing code that breaks compatibility or is context-specific | ❌ Revert to main's version |
| Hardcoding in pre-existing code | ❌ Revert |
| Duplicate/disposable versions of tests or prototypes | ⚠️ Keep only the essential one |

---

## 3. Revert out-of-scope files

To drop a change from the PR (without removing the file from history, just restoring main's current state):

```bash
# on branch FEATURE
git checkout MAIN -- path/to/file
git add path/to/file
git commit -m "revert: keep main's version of <file> (out of scope for this PR)"
git push origin FEATURE
```

Tip: list everything that needs a decision before starting, so nothing gets forgotten:
```bash
git diff MAIN...FEATURE --name-only > files_to_review.txt
```
Track (in that file, an issue, or the PR comments) what stays and what gets reverted.

---

## 4. Resolve conflicts

Conflicts should only show up in files that **remain** in the PR — files reverted to main's version are identical to it and won't conflict.

Common points of attention:
- **Registry/config files** (e.g., `setup.py`, route files, index/`__init__.py` files): tend to conflict due to line ordering.
  - Don't remove any declaration/entry that already existed.
  - Don't duplicate entries.
  - If the team has a "keep only the essentials" convention for these files, apply it here.

```bash
git checkout FEATURE
git merge origin/MAIN   # or rebase, per the team's convention
# resolve conflicting files manually
git add <resolved-files>
git commit
git push origin FEATURE
```

After resolving, double-check nothing got dropped:
```bash
git diff MAIN...FEATURE -- <critical-file>
```

---

## 5. Apply the project's code style

Quick checklist before marking ready for review:
- [ ] Comments in the project's standard language
- [ ] Naming convention followed (e.g., `CamelCase` for classes, `snake_case` for functions/variables)
- [ ] No dead code or leftover debug prints/logs
- [ ] No hardcoded values that should be parameters/config
- [ ] Relevant tests updated, if applicable

---

## 6. Add reviewers

```bash
gh pr edit <pr-number> --add-reviewer user1,user2
```
(or via the Git interface: PR → "Reviewers" → select people)

Agree in advance on how many reviewers the team requires by default (e.g., minimum of 2).

---

## 7. Communicating questions

Prefer commenting **directly on the PR**, on the specific line in question — it's easier to track than discussing loosely in another channel. Use other channels (chat, meeting) only for general questions, or ones without an exact spot in the code.

---

## 8. Mark as ready for review

1. Check the final diff:
   ```bash
   git diff MAIN...FEATURE --stat
   ```
2. Take the PR out of *draft* mode:
   ```bash
   gh pr ready <pr-number>
   ```
3. Let the team know the PR is ready for approval review.

---

## Reusable checklist (for any PR)

- [ ] Branch synced with main (no pending commits from it)
- [ ] PR opened (draft) targeting FEATURE → MAIN
- [ ] Diff mapped (`git diff MAIN...FEATURE --stat`)
- [ ] Scope defined: what goes in, what doesn't
- [ ] Out-of-scope files reverted to main's version
- [ ] Hardcoded/context-specific changes removed
- [ ] Duplicate/disposable versions removed
- [ ] Conflicts resolved (careful with config/index files)
- [ ] Code style applied
- [ ] Reviewers added
- [ ] PR marked "ready for review"
- [ ] Reviewers notified

✍ **Author:** Gabiel Rocha de Souza
📅 **Last update:** 2026
🔗 **License:** Free to use and distribute