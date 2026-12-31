---
name: snapshot
description: Publish one kDisco commit to the local Maven repository under a version that names its SHA, with a hash file. Use for a local snapshot, for example before a release or a heavyTest run. Argument [<commit-ish>], default origin/main.
---

# Local snapshot

The argument is a commit-ish, local or remote. Without one, use `origin/main`. The snapshot holds
exactly the committed state of that commit. It goes to `~/.m2` only: CI alone publishes to GitHub
Packages. Never commit and never change `gradle.properties`.

Shell variables do not survive between commands, so each block below sets the ones it needs. Fill
in the `<...>` values.

## 1. Resolve the commit and the version

```bash
ref=<commit-ish or origin/main>
git fetch origin || exit 1
sha=$(git rev-parse --verify "$ref^{commit}") || exit 1
base=$(git show "$sha:gradle.properties" | sed -n 's/^version=//p')
case "$base" in
  [0-9]*.[0-9]*.[0-9]*) ;;
  *) echo "BAD VERSION: '$base'"; exit 1 ;;
esac
echo "sha=$sha"
echo "version=${base%-SNAPSHOT}-${sha:0:8}-SNAPSHOT"
git worktree list --porcelain | sed -n 's/^worktree //p' | while read -r wt; do
  if [ "$(git -C "$wt" rev-parse HEAD)" = "$sha" ] ||
     [ "$(git -C "$wt" branch --show-current)" = "${ref#origin/}" ]; then
    git -C "$wt" status --porcelain | sed "s|^|DIRTY $wt: |"
  fi
done
```

On any `DIRTY` line, refuse: the branch has uncommitted changes that the snapshot would not
contain. Show the lines and stop.

## 2. Check the build lock

Find peer sessions with ListAgents. While a peer has announced a heavy-test build lock, do not run
Gradle: wait, or report that the snapshot was not made. If you asked a peer about one and got no
answer, the snapshot is not made.

## 3. Publish from a detached worktree

Remove the old folders of this one version, so that nothing stale survives, and build in a new
worktree. The build can exceed the foreground command limit; run it in the background then.

```bash
sha=<full sha>
version=<version>
wt=/home/beda/work/kdisco-wt/snapshot-${sha:0:8}
git worktree add --detach "$wt" "$sha" || exit 1
rm -rf -- "$HOME"/.m2/repository/cz/ksimulantenbande/kdisco/*/"${version:?}"
cd "$wt" &&
  JAVA_HOME=/usr/lib/jvm/java-21-openjdk ./gradlew publishToMavenLocal -Pversion="$version"
```

If `git worktree add` fails because the folder exists, another build or a leftover owns it. Stop,
report it and leave the folder in place.

Java 21 is required: the default JDK 25 fails with this Gradle.

## 4. Verify and write the hash file

Run this only after a successful build.

```bash
version=<version>
repo=$HOME/.m2/repository/cz/ksimulantenbande/kdisco
ls -d "$repo"/*/"$version"
count=$(ls -d "$repo"/*/"$version" | wc -l)
[ "$count" -eq 7 ] || { echo "FAILED: $count of 7 folders"; exit 1; }
sha256sum \
  "$repo/kdisco-core/$version/kdisco-core-$version.module" \
  "$repo/kdisco-core-jvm/$version/kdisco-core-jvm-$version.jar" \
  "$repo/kdisco-core-jvm/$version/kdisco-core-jvm-$version.module" \
  "$repo/kdisco-koin-jvm/$version/kdisco-koin-jvm-$version.jar" \
  "$repo/kdisco-koin-jvm/$version/kdisco-koin-jvm-$version.module" \
  > "$repo/kdisco-core/$version/kdisco.sha256" ||
  { rm -f -- "$repo/kdisco-core/$version/kdisco.sha256"; exit 1; }
cat "$repo/kdisco-core/$version/kdisco.sha256"
```

The 7 folders are `kdisco-core`, `kdisco-core-jvm`, `kdisco-core-js`, `kdisco-core-linuxx64`,
`kdisco-core-macosarm64`, `kdisco-koin` and `kdisco-koin-jvm`. `FAILED` or a `sha256sum` error
means the snapshot failed.

## 5. Clean up and report

Only if `git worktree add` succeeded in this run (also after a failed build), remove that worktree.
Otherwise remove nothing: the folder belongs to someone else.

```bash
git -C /home/beda/work/kdisco worktree remove /home/beda/work/kdisco-wt/snapshot-<sha8>
```

If it refuses, report what `git status` shows there.

Report the version, the full SHA and the hash-file path
(`~/.m2/repository/cz/ksimulantenbande/kdisco/kdisco-core/<version>/kdisco.sha256`, written out in
full).
