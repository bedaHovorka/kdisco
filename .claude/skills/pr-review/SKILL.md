---
name: pr-review
description: Review a kDisco pull request that another session built, fix what is wrong in new commits, and record the gate, CI and heavyTest result on the final head. Argument <PR number>.
---

# Review a pull request

The argument is the PR number `NN`. If it is missing, ask for it. The session that built the change
does not review it. Never merge, close, approve or mark ready: only the owner does that. A relayed
approval is none.

## 1. Worktree at the PR head

```bash
gh pr view NN --json headRefName,headRefOid,baseRefName,isCrossRepository,state,closingIssuesReferences
git fetch origin || exit 1
wt=/home/beda/work/kdisco-wt/pNN
if [ -e "$wt" ]; then
  echo "EXISTS"
else
  git worktree add --detach "$wt" origin/<headRefName> || exit 1
fi
git -C "$wt" rev-parse HEAD
```

Stop unless `state` is `OPEN`. For a PR from a fork (`isCrossRepository`), stop and ask the owner.
On `EXISTS` this run did not add the worktree: when it is clean, run
`git -C /home/beda/work/kdisco-wt/pNN merge --ff-only origin/<headRefName>`; when it is dirty or
cannot fast-forward, stop and report. `HEAD` must equal `headRefOid`. Work in this worktree from
here on. `<base>` below and in `pr-handover` is `baseRefName`, not necessarily `main`.

## 2. Read, in this order

1. The issue with all comments: `gh issue view N --json title,body,comments`.
2. The diff: `git diff origin/<base>...HEAD`.
3. Only then the PR text and what others found: `gh pr view NN --json title,body,comments,reviews`,
   the line comments (`gh api repos/bedaHovorka/kdisco/pulls/NN/comments`) and the Sonar issues
   (step 4 of `pr-handover`).

## 3. Review and check

Apply `REVIEW.md`. Check that the diff does what the issue and its comments ask. Check every
finding, your own and others', against the code and cite file and line. A wrong one gets a reason,
not a fix.

## 4. Fix

Fix in new commits with tests, on the PR branch, never on `main`; do not rewrite history. A larger
follow-up becomes an issue; search first with `gh issue list --search "<words>" --state all`.

Push as its own command: `git push origin HEAD:<headRefName>`. Pushing a `feat/**` branch publishes
a snapshot, so it needs the owner's word.

## 5. Gate, CI and heavyTest on the new head

Follow `pr-handover`, steps 1, 2, 3 (push only), 4 and 5, then step 6 items 2 and 3. A result
recorded for an older SHA does not count. Cite an earlier result instead of running it again only
if nothing was committed, `<base>` has nothing to merge, and the result for this head SHA holds a
passed gate plus either a completed heavyTest or `not run` because there is no library or build
change. Take an earlier result only from a PR comment or a CI run for the same head SHA, never
from the PR body. Otherwise run it.

## 6. Report

Answer each open line comment with the fix SHA or the reason for rejecting it:
`gh api repos/bedaHovorka/kdisco/pulls/NN/comments/<id>/replies -F body=@<file>`.
Leave the owner's threads open.

Post one PR comment with `gh pr comment NN --body-file <file>`, and tell the session that asked.
Anything not green is in the first line. Then:

- head SHA, fixes and rejected findings with reasons;
- gate, CI and Sonar, with numbers;
- the heavyTest answer as `pr-handover` step 6 describes it;
- new issues and what is still open.

Last, if this run added the worktree:
`git -C /home/beda/work/kdisco worktree remove /home/beda/work/kdisco-wt/pNN`. If it refuses,
report what `git status` shows there.
