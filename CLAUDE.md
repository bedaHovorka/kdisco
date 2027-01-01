# kDisco

Pure-Kotlin Multiplatform discrete-event and continuous simulation engine built on coroutines
(JVM, JS, Native). Modules: `kdisco-core` (engine) and `kdisco-koin` (Koin integration).
Usage examples are in `README.md` and `kdisco-core/src/commonTest`.

## Commands

- Gate for every PR: `./gradlew ktlintCheck detekt build`. `./gradlew ktlintFormat` fixes formatting.
  Gradle needs JDK 21 (`JAVA_HOME=/usr/lib/jvm/java-21-openjdk`); the default JDK 25 fails.
- JVM tests: `./gradlew :kdisco-core:jvmTest :kdisco-koin:jvmTest`; one class with
  `--tests "cz.ksimulantenbande.kdisco.<Class>"`.
- Coverage: `./gradlew koverXmlReport` writes `build/reports/kover/report.xml`.
- Benchmarks are excluded from every default task. Run them on native, which is what the
  fast-sim CLI uses: `./gradlew :kdisco-core:linuxX64Test -PrunBenchmarks=true --tests
  "cz.ksimulantenbande.kdisco.TickSchedulingBenchmark"`. `jvmTest` gives a JIT-warmed comparison.
- A gate that finishes in a second or two after a rebase came from the Gradle build cache. When
  the result must be trusted, add `--rerun-tasks` or wait for CI.

## What the code does not show

- Put engine logic in `commonMain`. Coverage is measured on the JVM target only (Kover), so code
  in `nonJvmMain`, `jsMain` and `nativeMain` is never covered and is excluded from the gate.
- The SonarCloud gate judges new code: coverage of at least 80 %, counting branch conditions as
  well as lines, and duplication of at most 3 %. Cognitive complexity above 15 per function fails
  in CI only; detekt does not report it. Fix a red gate; a green gate needs no extra tests.
- Pre-existing ktlint and detekt findings are in `<module>/config/*/baseline.xml`. New code must
  be clean, so the baselines are never regenerated to silence a finding.
- Before changing Sonar properties or the Sonar CI job, read `docs/sonarcloud.md`.
- Tests assert with assertK. `kotlin.test` is used only for `@Test`.
- A `Simulation` runs once; a second `run()` throws. The "Threading" KDoc on `Simulation` is the
  contract for callers on other threads.
- On the JVM the active Koin context is an `InheritableThreadLocal`, so it does not follow a
  coroutine to another dispatcher thread.

## Branches, CI and releases

- The owner merges pull requests in the GitHub UI. Agents do not merge; a deny rule in
  `.claude/settings.json` blocks `gh pr merge`.
- Before the owner merges a pull request, `/pr-handover` records the gate and the heavyTest
  result (heavyTest runs for library or build changes only).
- A push to `main` or `feat/**`, and a manual run of the CI workflow on any branch, runs
  `publish-snapshot`, which overwrites the current `-SNAPSHOT` in GitHub Packages. Consumers
  such as interlockSim may be pinned to it, so ask before pushing a `feat/**` branch and name
  other branches differently; they reach CI through the pull request.
- Only CI publishes. A `v*` tag push runs `gradle-release.yml`. The procedure is the `/release`
  skill, which the owner starts.
- The main checkout stays on `main`. Work on any other branch in its own worktree, created with
  an absolute path: `git worktree add /home/beda/work/kdisco-wt/<name> <branch>`.
- The version is the `version` line in `gradle.properties`.
