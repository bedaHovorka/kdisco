# GitHub Copilot instructions for kDisco

Follow [CLAUDE.md](../CLAUDE.md) in the repository root. It holds the commands, the quality
gate, and the branch and release rules, and it is the single source for them.

The three points that matter most for a pull request:

- The gate is `./gradlew ktlintCheck detekt build`, and CI adds the SonarCloud quality gate.
- Tests assert with assertK; `kotlin.test` is used only for `@Test`.
- Do not regenerate the ktlint or detekt baselines to silence a finding.
