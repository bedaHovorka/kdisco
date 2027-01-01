---
name: release
description: Release a kDisco version to GitHub Packages (local snapshot test, release branch, tag push, follow-up SNAPSHOT bump PR). Started by the owner with the version, for example /release 0.7.1.
disable-model-invocation: true
---

# Release kDisco

The argument is the version to release, `X.Y.Z`. If it is missing, ask for it.

A released version in GitHub Packages cannot be replaced, and the tag push is what publishes it.
Everything before the tag push can be undone; the tag push cannot. Only CI publishes: the local
`gh` token has no `write:packages` scope.

## 1. Agree the release commit

- Ask the owner which commit is released. It is usually the tip of `origin/main`. A hotfix for an
  older minor line may start from the previous release tag instead.
- Check that CI is green on that commit: `gh run list --branch main --limit 3`.
- If other sessions depend on the current `-SNAPSHOT`, tell the owner that the follow-up PR in
  step 6 will publish a new `-SNAPSHOT` once it is merged.

## 2. Local snapshot test

Do this before any version change, because it finds packaging and consumer breakage while
nothing is published.

- Use the `snapshot` skill on the commit agreed in step 1. That is not yet the commit that gets
  tagged: the two differ only in the `version` line, so this test does not cover resolving `X.Y.Z`.
- Have a consumer build against it from `mavenLocal()`, pinning the SHA version that the skill
  reports. For interlockSim, ask its session or the owner to run that build and report the result.
- Report the outcome to the owner and continue only when it passed.

## 3. Release branch and version bump

`main` requires a pull request, so the release commit lives on its own branch.

```bash
git fetch origin
git worktree add -b release/X.Y.Z /home/beda/work/kdisco-wt/release-X.Y.Z <release-commit>
cd /home/beda/work/kdisco-wt/release-X.Y.Z
# set version=X.Y.Z in gradle.properties, then:
git commit -am "bump to X.Y.Z"
```

The commit changes only the `version` line. Check with `git show --stat`.

## 4. Push the branch and the tag

Ask the owner before this step and name the tag and the commit it will point at.

```bash
git push origin release/X.Y.Z
git tag vX.Y.Z <bump-commit>
git push origin vX.Y.Z
```

`release/**` is not a snapshot branch, so the branch push publishes nothing. The tag push starts
`.github/workflows/gradle-release.yml`, which builds, creates the GitHub Release and runs
`./gradlew publish`.

## 5. Verify

```bash
gh run list --workflow gradle-release.yml --limit 1
gh run watch <run-id>
gh release view vX.Y.Z
gh api users/bedaHovorka/packages/maven/cz.ksimulantenbande.kdisco.kdisco-core/versions --jq '.[0:3][].name'
```

The local token can list versions but cannot download artifacts. Ask a consumer session to
confirm that `X.Y.Z` resolves.

## 6. Bring the release into main

On the release branch, set `version` to the next `-SNAPSHOT` (for example `X.Y.(Z+1)-SNAPSHOT`),
commit as `bump to <next>-SNAPSHOT`, push, and open a pull request into `main` titled
`Release X.Y.Z: bring release commit into main, bump to <next>-SNAPSHOT`.

The owner merges it. The merge is a push to `main`, so `publish-snapshot` then publishes the new
`-SNAPSHOT`. The previous `-SNAPSHOT` stays as last published.

## 7. Finish

After the owner reports the merge:

- `git fetch origin`, then `git merge --ff-only origin/main` in the main checkout.
- `git worktree remove /home/beda/work/kdisco-wt/release-X.Y.Z`.
- Tell the peer sessions the version, the tag commit and the new `main` commit.
- Report to the owner: tag and commit, the GitHub Release URL, the package versions listed, and
  anything that was not verified.
