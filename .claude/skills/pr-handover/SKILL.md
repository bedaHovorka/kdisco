---
name: pr-handover
description: Hand a kDisco pull request over for review and merge. Run by the session that built the change - gate, push, draft PR, CI and Sonar, heavyTest result, squash message. Argument [<PR number>]; without one, the draft PR is created from the current branch.
---

# Hand over a pull request

Run this in the worktree of the PR branch, never on `main`. The result belongs to one head SHA: any
new commit on the PR voids it, also a documents-only commit or a merge of `main`. Then repeat from
step 1. Never merge, close, approve or mark ready: only the owner does that. A relayed approval is
none.

## 1. Bring the branch up to date

```bash
git status --porcelain
git fetch origin
git merge origin/main
git diff --stat origin/main...HEAD
```

`git status` must print nothing: an uncommitted edit passes the local gate and is missing from the
push. Commit it or stop. Merge, never rebase or force-push. Check that the diff lists only files of
this change.

## 2. Gate the last commit

Ask first whether a peer session holds a heavy-test build lock; no Gradle run while one does. Run
in the background with the output in a log file:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk ./gradlew ktlintCheck detekt build --rerun-tasks > <log> 2>&1
```

Java 21 is required: the default JDK 25 fails with this Gradle. `--rerun-tasks` keeps the build
cache from answering. One failed test is a failed gate, never "only load". Call a test flaky only
after the same failure on `origin/main`. A fix is a new commit: run the gate again.

## 3. Push and open the draft PR

A push of a `feat/**` branch publishes a snapshot: ask the owner first. Push as its own command,
then compare the two SHAs:

```bash
git push origin HEAD:<branch>
```

```bash
git ls-remote origin refs/heads/<branch>
git rev-parse HEAD
```

A rejected push means someone else pushed: fetch, merge `origin/<branch>` and start again at step 1.

If the branch has no PR yet:

```bash
gh pr create --draft --base main --head <branch> --title "<title>" --body-file <file>
```

Otherwise update it with `gh pr edit <PR> --body-file <file>`. The text says:

- `Closes #N`;
- what changed;
- what was checked, with numbers (tests run and failed, coverage, duplication);
- what is not done;
- the heavyTest answer (`pending` until step 5);
- "needs a reviewer session before the merge".

## 4. Wait for CI and Sonar of this head

```bash
gh pr view <PR> --json headRefOid,mergeable
gh pr checks <PR> --watch
gh run list --commit <full sha>
curl -s 'https://sonarcloud.io/api/issues/search?componentKeys=bedaHovorka_kdisco&pullRequest=<PR>&resolved=false'
```

`headRefOid` must equal `HEAD`. Run the watch in the background. An empty or partial check list is
not green: `Build and Test` and `SonarCloud` must both have succeeded for this SHA. A green
`SonarCloud` job means the quality gate passed; also report the open issues from the last command.
Details are in `docs/sonarcloud.md`.

On red, find the cause first (`gh run view <run-id> --log-failed`). Code: fix and go to step 1.
Network or runner: `gh run rerun <run-id> --failed`. A run without a test result is a missing
result, not a pass.

## 5. heavyTest

```bash
git diff --name-only origin/main...HEAD |
  grep -E '^(kdisco-core/|kdisco-koin/|gradle/|gradle\.properties$)|\.gradle\.kts$'
```

No output means no library or build change: record `heavyTest: not run — <reason>` and go to
step 6. Otherwise:

1. Use the `snapshot` skill on the head SHA. It reports the version, the full SHA and the hash file.
2. Send the interlockSim session a direct message:
   `heavy-tests kdisco <version> <kDisco sha> <hash file> branch=<branch> mode=all`
   where `<branch>` is the application branch that the task names, else `develop`.
3. Wait for the answer. It must name the same kDisco SHA and version, and its hash table must match
   the hash file.

If the snapshot fails, or that session or its `heavy-tests` skill is not available, record
`heavyTest: not run — <reason>`. Never report it as passed.

## 6. Record and hand over

1. Post the result with `gh pr comment <PR> --body-file <file>`, so that the owner sees it before
   merging. It holds the head SHA, the gate, CI and Sonar, and the heavyTest verdict or `not run`
   with the reason. After a run it also holds the snapshot version and SHA, mode, application
   branch and SHA, test counts, and the `KDISCO-RUN` lines and hash table as returned.
2. Put the same heavyTest answer in the PR text (`gh pr edit <PR> --body-file <file>`).
3. Write `~/Desktop/<PR>.txt`, the squash message: a summary line in the imperative, under about 70
   characters, with `(#N)`; a blank line; what changed and why, including anything a consumer must
   know; the `Co-Authored-By:` trailers of the branch's commits.
4. Tell the owner, and the session that asked, the PR number, the head SHA and whatever is not
   green, first. Push nothing more unless asked.
