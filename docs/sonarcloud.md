# SonarCloud, coverage and CI notes

Read this before changing Sonar properties, the Kover setup, or the Sonar job in
`.github/workflows/gradle-ci.yml`. It records why the configuration is the way it is and what
the SonarCloud server does that the repository cannot show.

The quality gate itself is summarised in `CLAUDE.md`; this file holds the detail.

## Build and CI configuration

- **Coverage is Kover, not JaCoCo** — JaCoCo does not understand Kotlin Multiplatform.
  Kover emits a JVM-target XML report that Sonar reads via
  `sonar.coverage.jacoco.xmlReportPaths`.
- **Only the JVM target is covered.** `commonMain` is compiled into the JVM target and
  `commonTest` runs there, so this covers essentially the whole engine; the platform
  `actual`s in `jvmMain` / `jsMain` / `nativeMain` are the known blind spot. `jvmMain` is
  measured; the source sets the JVM target never compiles — `nonJvmMain`, `jsMain`,
  `nativeMain` — are in `sonar.coverage.exclusions`, because reporting them as 0 %
  covered would fail the new-code coverage gate on any change that merely touches them.
  They are still analysed for bugs, smells and duplication.
- **The gate really does enforce coverage.** The default *Sonar way* gate conditions are
  `new_coverage ≥ 80 %`, `new_duplicated_lines_density ≤ 3 %`,
  `new_security_hotspots_reviewed = 100 %` and A ratings for reliability, security and
  maintainability — all on **new code only**. `new_coverage` is skipped when a change has
  no coverable new lines, which is why a config-only PR can pass showing 0 %.
- **Benchmarks are excluded** from coverage and from Sonar analysis
  (`TickSchedulingBenchmark`, `ScaleBenchmark`) so they neither inflate coverage nor
  count as debt.
- **Baselines.** Pre-existing findings are baselined in `<module>/config/ktlint/baseline.xml`
  and `<module>/config/detekt/baseline.xml`. New code must be clean; never regenerate a
  baseline to silence a new finding. Regenerate deliberately with
  `./gradlew ktlintGenerateBaseline detektBaseline` after a genuine ruleset change.
- **Sonar is per-module.** `sonar.sources` / `sonar.tests` / `sonar.java.binaries` /
  `sonar.java.libraries` are declared in each module's `build.gradle.kts`, never in the
  root script, so no file is indexed twice. Because these are KMP modules with no `java`
  source sets the plugin cannot auto-detect `sonar.java.libraries`; each module has a
  `sonarJavaLibraries` task that writes its own resolved JVM classpath to
  `build/sonar/java-libraries.txt` (resolving it inside the `sonar {}` block would
  re-introduce cross-project configuration resolution). Without it every Kotlin rule
  needing type resolution silently degrades.
- **Every analysis must be scoped.** CI passes `sonar.pullrequest.*` when a PR is open and
  `sonar.branch.name` otherwise, and hard-fails when neither can be determined — an
  unscoped run silently overwrites the trunk analysis. PR runs also pass
  `-Dsonar.qualitygate.wait=true`, so a red quality gate fails the job for real. Ref names
  reaching that scope are validated against `^[A-Za-z0-9._/+,-]+$` and the resulting
  argument string is handed to the build through `$SONAR_ARGS` rather than a `${{ }}`
  splice, because git permits shell metacharacters in a branch name.
- **One CI run per pull request, except from a `feat/**` branch.** The `push` trigger lists
  only `main` and `feat/**` (the latter because `publish-snapshot` needs a push-triggered
  build); every other branch reaches CI through `pull_request`. Listing a branch in both
  makes GitHub run the whole workflow twice for one push, so a pull request from a
  `feat/**` branch does get two runs per push: one push-triggered, one pull-request
  triggered. That duplication is accepted for the snapshot. The Sonar job narrows it
  further and runs only for a pull request from this repository or a push to `main`; a
  push to `feat/**` skips it — the free plan accepts feature-branch analyses but retains
  nothing from them.
- **`develop` is a pull-request base only.** The `pull_request` trigger lists `develop`, but
  the `push` trigger does not, so a push to `develop` starts no workflow even though the
  `publish-snapshot` condition names that branch.
- **Encoding.** `sonar.sourceEncoding` and `JavaCompile.options.encoding` are pinned to
  UTF-8; the KDoc in this codebase is full of en-dashes and arrows, and a stale platform
  default renders them as mojibake in the analysis.
- **Cognitive complexity is checked only by Sonar.** Rule `kotlin:S3776` fails a function above
  15. detekt does not report it with the current `config/detekt/detekt.yml`, so a function can
  pass the local gate and still fail the Sonar job in CI.
- **No GitHub binding.** The SonarCloud project was created through the API, so it has no ALM
  binding and SonarCloud posts no decoration comment on pull requests. The gate is still enforced
  by `-Dsonar.qualitygate.wait=true`. Binding is a UI action: project → Administration → GitHub.

## One-time SonarCloud project setup

CI needs a `SONAR_TOKEN` repository secret. The SonarCloud job runs on Java 17 while the
Kotlin `jvmTarget` stays at 11. The host Java version is not the constraint it looks like:
the Gradle scanner auto-provisions its own JRE (host Java 11+ is enough), and without
auto-provisioning SonarCloud has required Java 21+ since 2026-07-20 — Java 17 support for
the scanner runtime was removed then.

kDisco uses the default **`previous_version`** new-code period. That window spans a whole
release, which is acceptable for a project this size. A tighter window would require a
New Code Definition set at project-creation time (`newCodeDefinitionType` parameter of
`api/projects/create`) — every `api/new_code_periods/*` endpoint is 404 on SonarCloud,
and the free-plan UI does not expose it. Do **not** set `sonar.leak.period` to
`previous_analysis`; SonarCloud does not accept that value (it is a legacy SonarQube
leak-period option, absent even from current SonarQube Server docs), and the scanner
rejects it on the first *branch* analysis with:

```
Invalid new code period 'previous_analysis': version is none of the existing ones:
[0.6.2-SNAPSHOT]. Please contact a project administrator to correct this setting
```

**Trap — `api/projects/create` ignores its `branch` parameter.** Creating the project with
`-d branch=main` still produces a main branch named `master`. Every CI run that passes
`sonar.branch.name=main` then creates a second branch that the free plan discards, and the
trunk analysis never updates. After creating a project always rename the branch and verify:

```bash
curl -u "$SONAR_TOKEN:" -X POST 'https://sonarcloud.io/api/project_branches/rename' \
  -d project=bedaHovorka_kdisco -d name=main

curl -u "$SONAR_TOKEN:" \
  'https://sonarcloud.io/api/project_branches/list?project=bedaHovorka_kdisco'
```

**Rule — never verify a Sonar setting by reading it back.** `api/settings/set` returns 204
and `api/settings/values` echoes the stored value without validating it. The scanner
validates on the first *branch* analysis; a pull-request analysis always computes its own
diff and bypasses the new-code period check entirely, so a green PR gate is not evidence
the setting is accepted. Verify against an analysis result instead:

- Check `api/qualitygates/project_status?projectKey=bedaHovorka_kdisco` — look at
  `ignoredConditions` (true means the gate was waived) and the individual condition
  statuses. A trunk snapshot with no new code answers `"status": "NONE"` with an empty
  `conditions` array and no `ignoredConditions` field — that is healthy, not broken;
  check a recent PR analysis instead.
- Read `new_coverage` / `new_uncovered_conditions` from
  `api/measures/component?component=bedaHovorka_kdisco&metricKeys=new_coverage,new_uncovered_conditions`
  rather than trusting a green tick.

Note that a project's **first** analysis passes new-code conditions for free
(`"ignoredConditions": true`). A first green gate is not evidence the gate works — the
second analysis, once a baseline exists, judges it for real.

**Note on `new_coverage`**: it counts **branch conditions as well as lines**. A diff whose
lines are fully covered can still sit far below the 80% threshold if `?:` branches go
untested. The per-file `component_tree` view shows only line coverage and can read 100%
while the project total does not.
