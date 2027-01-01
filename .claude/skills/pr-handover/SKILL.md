---
name: pr-handover
description: Hand a kDisco pull request over for review and merge. Run by the session that built the change - gate, push, draft PR, CI and Sonar, heavyTest result, squash message. Argument [<PR number>]; without one, the draft PR is created from the current branch.
---

# Hand over a pull request

Run this in the worktree of the PR branch, never on `main`. The result belongs to one head SHA: any
new commit on the PR voids it, also a documents-only commit or a merge of the base branch. Then
repeat from step 1. Never merge, close, approve or mark ready: only the owner does that. A relayed
approval is none.

`<base>` below is the PR's base branch: `gh pr view <PR> --json baseRefName --jq .baseRefName`.
Without a PR it is `main`, unless the task names another base.

## 1. Bring the branch up to date

```bash
dirty=$(git status --porcelain) &&
  { [ -z "$dirty" ] || { echo "DIRTY"; echo "$dirty"; false; }; } &&
  git fetch origin &&
  git merge origin/<base> &&
  git diff --stat origin/<base>...HEAD
```

On `DIRTY`, commit or stop: an uncommitted edit passes the local gate and is missing from the push.
On a merge conflict, resolve it, commit and run the gate; if the right resolution is unclear, stop
and report. Merge, never rebase or force-push. Check that the diff lists only files of this change.

## 2. Gate the last commit

Find peer sessions with ListAgents. No Gradle run while a peer has announced a heavy-test build
lock. If you asked a peer about one and got no answer, treat the gate as not run. Run it
in the background with the output in a log file:

```bash
{ git rev-parse HEAD
  JAVA_HOME=/usr/lib/jvm/java-21-openjdk ./gradlew ktlintCheck detekt build --rerun-tasks
  status=$?
  echo "exit=$status"
  [ "$status" -eq 0 ]
} > <log> 2>&1
```

The gate passed only if the first line of the log is the current `HEAD`, its last line is `exit=0`
and it holds `BUILD SUCCESSFUL`. Anything else, also a log without an `exit=` line, is not a pass.

Java 21 is required: the default JDK 25 fails with this Gradle. `--rerun-tasks` keeps the build
cache from answering. One failed test is a failed gate, never "only load". Call a test flaky only
after the same failure on `origin/<base>`. A fix is a new commit: run the gate again.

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
gh pr create --draft --base <base> --head <branch> --title "<title>" --body-file <file>
```

Otherwise update it: start from the current body
(`gh pr view <PR> --json body --jq .body > <file>`), edit the file and run
`gh pr edit <PR> --body-file <file>`. The text says:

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
curl -sSf 'https://sonarcloud.io/api/issues/search?componentKeys=bedaHovorka_kdisco&pullRequest=<PR>&resolved=false'
```

`headRefOid` must equal `HEAD`. Run the watch in the background. An empty or partial check list is
not green: `Build and Test` and `SonarCloud` must both have succeeded for this SHA. A green
`SonarCloud` job means the quality gate passed; also report the open issues from the last command.
If `curl` fails, the issues are unknown, not zero.
Details are in `docs/sonarcloud.md`.

On red, find the cause first (`gh run view <run-id> --log-failed`). Code: fix and go to step 1.
Network or runner: `gh run rerun <run-id> --failed`. A run without a test result is a missing
result, not a pass.

## 5. heavyTest

```bash
files=$(git diff --name-only --no-renames origin/<base>...HEAD) &&
  props=$(git diff -U0 origin/<base>...HEAD -- gradle.properties) ||
  { echo "DIFF FAILED"; exit 1; }
hits=$(printf '%s\n' "$files" |
  grep -E '^(kdisco-core/|kdisco-koin/|gradle/|kotlin-js-store/|gradlew(\.bat)?$)|\.gradle\.kts$')
other=$(printf '%s\n' "$props" | grep -E '^[+-]' | grep -vE '^(\+\+\+ |--- |[+-]version=)')
if [ -n "$hits$other" ]; then
  echo "CLASS: library or build change"
  printf '%s\n' "$hits" "$other"
else
  echo "CLASS: no library or build change"
fi
```

`DIFF FAILED`, or no `CLASS:` line, is an error, not "no change": fix it and run the block again.
CI files under `.github/` are left out on purpose: they do not change the jar that heavyTest runs.
By ruling, a `gradle.properties` change that only alters the `version` line is not a build change.
On `CLASS: no library or build change` record `heavyTest: not run — <reason>` and go to step 6.
Otherwise:

1. Use the `snapshot` skill on the head SHA. It reports the version, the full SHA and the hash file.
2. Send the interlockSim session a direct message:
   `heavy-tests kdisco <version> <kDisco sha> <hash file> branch=<branch> mode=all`
   where `<branch>` is the application branch that the task names, else `develop`.
3. Wait for the answer. It must name the same kDisco SHA and version, its hash table must match all
   5 lines of the hash file, and it must give the test counts, the application branch and commit
   SHA, the JDK, the run time and the resolved artifact paths. Otherwise record
   `heavyTest: not run — <reason>`.
4. Compare the test counts with a baseline that the answer or the task states, and name it. Without
   one, record that the comparison is missing.
5. Record a FAIL as failed: the PR is not green. A code fix goes back to step 1.

If no interlockSim session is open, ask the owner to open one and wait for the answer. If the
snapshot fails, the owner opens none, or the `heavy-tests` skill is not available, record
`heavyTest: not run — <reason>`. Never report it as passed.

## 6. Record and hand over

1. Post the result with `gh pr comment <PR> --body-file <file>`, so that the owner sees it before
   merging. It holds the head SHA, the gate, CI and Sonar, and the heavyTest verdict or `not run`
   with the reason. After a run it also holds the snapshot version and SHA, mode, application
   branch and SHA, JDK, run time, resolved artifact paths, test counts with the baseline (or that
   the comparison is missing), and the `KDISCO-RUN` lines and hash table as returned. For `kdisco-koin` it
   states what the resolved paths show: tested if a `kdisco-koin` jar of this version is among them,
   otherwise "kdisco-koin: hash checked, not tested by interlockSim".
2. Put the same heavyTest answer in the PR text, starting from the current body (step 3).
3. Write `~/Desktop/<PR>.txt`, the squash message: a summary line in the imperative, under about 70
   characters, with `(#N)`; a blank line; what changed and why, including anything a consumer must
   know; the `Co-Authored-By:` trailers of the branch's commits.
4. Tell the owner, and the session that asked, the PR number, the head SHA and whatever is not
   green, first. Push nothing more unless asked.
