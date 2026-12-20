# Review rules for kDisco

- A failure in this repo means a simulation that gives wrong results, differs between runs with
  the same seed, hangs, or breaks public API that a pinned consumer uses. That is always Important.
- A claim about behaviour needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- Skip the Gradle wrapper, the ktlint and detekt baselines, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
