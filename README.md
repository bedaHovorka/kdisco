# kDisco

**Pure-Kotlin Multiplatform engine for combined discrete-event and continuous simulation.**

kDisco follows the class structure of [jDisco](https://github.com/bedaHovorka/jdisco) — a Java library for combined discrete-event and continuous simulation written by Keld Helsgaun (Roskilde University, Denmark) — and implements it in Kotlin on top of coroutines. It does not depend on jDisco.

> **Status:** kDisco is pre-1.0. The current release is 0.7.0.

| Module | Targets | Runtime dependencies |
|---|---|---|
| `kdisco-core` | JVM (11+), JS (IR; browser and Node.js), `linuxX64`, `macosArm64` | `kotlinx-coroutines-core` |
| `kdisco-koin` | JVM | `kdisco-core`, `koin-core` |

## Architecture

```
kdisco-core
├── commonMain   the simulation engine: Process, Continuous, Variable, Head, Link,
│                Simulation, Resource, SimulationController, the RKF45 integrator, …
├── jvmMain      platform actuals (see below)
├── jsMain       platform actuals
├── nativeMain   platform actuals
└── nonJvmMain   the Random implementation shared by JS and Native
```

All simulation logic lives in `commonMain`. The platform source sets hold only three small
`actual`s: the holder of the active simulation, the seeded random-number generator, and a math
shim for the integrators. For the same seed, the random distributions draw the same values on
every target.

Each `Process` runs as a coroutine. The event loop in `Simulation.run()` resumes every process
body itself, so a simulation stays on the thread that runs `run()`; the "Threading" section of
the `Simulation` KDoc is the contract for callers on other threads.

## Core Classes

Package `cz.ksimulantenbande.kdisco`.

| Class | Purpose |
|---|---|
| `Process` | Discrete process; its `actions()` body suspends in `hold`, `passivate`, `waitUntil`, … |
| `Continuous` | Continuous process; `derivatives()` sets the rates of its state variables |
| `Variable` | Piecewise-continuous state variable, integrated while started |
| `Head` / `Link` | Doubly-linked circular list and its membership base class |
| `Simulation` | Simulation control and clock; runs once |
| `Resource` | Fixed-capacity resource with a FIFO wait queue (`reserve` / `release`) |
| `SimulationController` | Pause, resume, single-step and throttle a running simulation |
| `SimulationEvent` | Events delivered to `Simulation.onEvent` listeners |
| `Random` | Seeded generator with `uniform`, `normal`, `negexp`, `poisson`, `erlang`, … |

## Quick Start

### 1. Add the dependency

kDisco is published to GitHub Packages. That registry requires a token with the `read:packages`
scope, also for public packages.

```kotlin
// build.gradle.kts
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/bedaHovorka/kdisco")
        credentials {
            username = System.getenv("GITHUB_ACTOR")
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("cz.ksimulantenbande.kdisco:kdisco-core:0.7.0")
}
```

### 2. Write a simulation

```kotlin
import cz.ksimulantenbande.kdisco.*

class Customer : Process() {
    override suspend fun actions() {
        println("Customer arrives at t=${time()}")
        hold(5.0)   // service takes 5 time units
        println("Customer leaves at t=${time()}")
    }
}

suspend fun main() {
    runSimulation(endTime = 100.0) {
        // Create and activate 3 customers with staggered arrivals
        repeat(3) { i ->
            val c = Customer()
            Process.activate(c, delay = i * 10.0)
        }
    }
}
```

### 3. Continuous simulation example

```kotlin
import cz.ksimulantenbande.kdisco.*

/** A simple exponential-decay process: dx/dt = -k*x */
class Decay(private val k: Double, x0: Double) : Continuous() {
    val x = Variable(x0)

    override suspend fun actions() {
        x.start(); this.start()   // include x and this process in the integration
        hold(50.0)                // simulate for 50 time units
        println("x(${time()}) = ${x.state}")
        this.stop(); x.stop()
    }

    override fun derivatives() {
        x.rate = -k * x.state
    }
}

suspend fun main() {
    runSimulation {
        val decay = Decay(k = 0.1, x0 = 100.0)
        Process.activate(decay)
    }
}
```

A `Variable` and a `Continuous` take part in the integration only between `start()` and `stop()`.

### 4. State events (zero-crossing detection)

For hybrid models that must react at the *exact* instant a continuous variable crosses a
boundary, use `waitCrossing { g(state, t) }`. The engine locates the sign change of the guard
*within* an integration step by root-finding and resumes the process precisely at the crossing
time — so you can leave `dtMax` at its natural value instead of forcing a tiny step to keep the
overshoot negligible.

```kotlin
class Train(private val speed: Double, private val boundary: Double) : Continuous() {
    val position = Variable(0.0)

    override fun derivatives() { position.rate = speed }

    override suspend fun actions() {
        position.start(); this.start()
        // Resumes exactly when position reaches the block boundary.
        waitCrossing { boundary - position.state }
        println("Reached boundary at t=${time()}, x=${position.state}")
        this.stop(); position.stop()
    }
}
```

Unlike `waitUntil { position.state >= boundary }`, which only re-checks the condition after each
accepted step (resolving the crossing to within one whole step), `waitCrossing` pinpoints the
crossing time. This lets the adaptive error controller choose large steps, cutting derivative
evaluations by orders of magnitude for models that were previously pinned to a tiny `dtMax`.

`waitCrossing` is *edge-triggered*: it fires only on a strict sign change of the guard observed
at accepted step endpoints. For threshold-reach conditions on variables that may come to rest
(e.g. a braking train asymptoting to a stop at the boundary), use the *level-triggered*
`waitUntilCrossing { g(state, t) }` instead. It resumes as soon as `guard() <= 0` holds —
returning immediately if already satisfied, re-tested after every discrete event and every
accepted step like a `waitUntil` condition — while still root-finding a within-step transition
with `waitCrossing`'s precision:

```kotlin
// Safe threshold wait: precise when the crossing occurs inside a step, and still released
// if the position is already past (or stalls just past) the boundary.
waitUntilCrossing { boundary - position.state }
```

## Kotlin DSL

```kotlin
// Build a simulation, then run it. run() is a suspend function and a Simulation runs once.
val sim = simulation(seed = 42) {
    Process.activate(MyProcess())
    Process.activate(MyProcess(), delay = 5.0)
}
sim.run(100.0)

// Head traversal as Kotlin Sequence
val queue = Head()
queue.asSequence().forEach { link -> /* ... */ }
queue.asSequenceOf<Customer>().filter { it.priority > 3 }
```

`runSimulation(endTime) { … }` does both steps in one call.

## Benchmarks

`kdisco-core/src/commonTest/kotlin/cz/ksimulantenbande/kdisco/TickSchedulingBenchmark.kt`
measures per-tick scheduling overhead for fast-sim-shaped workloads (six patterns:
single driver tick loop, co-scheduled entities, per-tick spawn, per-tick wake of a
passivated worker, a tick loop with continuous integration active, and a deep-queue
sweep isolating `removeFirst()` depth-scaling). It's excluded from default
`build`/`test`/`allTests` runs (including CI) on every target because its iteration
counts (up to 1M ticks) are too slow/flaky under Kotlin/JS and prone to CI timing
variance. The primary target is `linuxX64Test` (native, the fast-sim CLI's runtime —
no JIT; this pulls in the extra `linkDebugTestLinuxX64` compile/link task automatically
before the test binary runs). The `runBenchmarks`-gated `testLogging.showStandardStreams`
in `build.gradle.kts` already prints the per-pattern `ns/tick` lines when
`-PrunBenchmarks=true` is set; add `--info` if you also want Gradle's link progress:

```bash
./gradlew :kdisco-core:linuxX64Test -PrunBenchmarks=true --tests "cz.ksimulantenbande.kdisco.TickSchedulingBenchmark" --info
# jvmTest comparison point (JIT-warmed):
./gradlew :kdisco-core:jvmTest      -PrunBenchmarks=true --tests "cz.ksimulantenbande.kdisco.TickSchedulingBenchmark" --info
```

## Koin Integration (`kdisco-koin`)

The `kdisco-koin` module provides first-class [Koin](https://insert-koin.io/) dependency injection for simulations.

### Why?

Simulation models often have shared resources (queues, monitors, statistics collectors, configuration) that multiple processes depend on. Koin eliminates manual wiring and gives each simulation run an isolated DI context.

### Setup

```kotlin
// build.gradle.kts
dependencies {
    implementation("cz.ksimulantenbande.kdisco:kdisco-koin:0.7.0")
}
```

### Define a module

```kotlin
val shopModule = simulationModule {
    single { ServiceQueue() }          // one per simulation
    single { SimulationStats() }
    factory { params -> Customer(params.get()) }  // new per injection
    factory { params -> Server(params.get<Double>()) }
}
```

### Write DI-aware processes

```kotlin
class Customer(private val id: Int) : KoinProcess() {
    private val queue: ServiceQueue by inject()
    private val stats: SimulationStats by inject()

    override suspend fun actions() {
        stats.recordArrival(time())
        queue.enqueue(this)
        passivate()
        stats.recordDeparture(time())
    }
}
```

### Run

`koinSimulation` builds the Koin context, runs the simulation until `endTime`, and closes the
context when the run ends. Take what you want to read afterwards out of the context inside the
setup block.

```kotlin
var stats: SimulationStats? = null

koinSimulation(shopModule, endTime = 5000.0) {
    stats = get()

    val server: Server = get { parametersOf(3.0) }
    Process.activate(server)

    repeat(100) { i ->
        val c: Customer = get { parametersOf(i) }
        Process.activate(c, delay = i * 2.0)
    }
}

println("Average wait: ${stats?.averageWait()}")
```

### Parameter sweeps

```kotlin
val runs = koinSimulationSweep(shopModule, params = listOf(1.0, 2.0, 5.0), endTime = 10_000.0) { serviceTime ->
    val server: Server = get { parametersOf(serviceTime) }
    Process.activate(server)
    // ... add customers ...
}
```

Each run gets a fresh Koin context — singletons are isolated, no cross-contamination between parameter values.

### Key classes

| Class / Function | Description |
|---|---|
| `KoinProcess` | `Process` subclass with `get()` / `inject()` |
| `KoinContinuous` | `Continuous` subclass with `get()` / `inject()` |
| `koinSimulation()` | Entry point — creates simulation + Koin context |
| `koinSimulationSweep()` | Run N simulations with varying parameters |
| `simulationModule {}` | Sugar for `module {}` signaling simulation use |
| `activeSimulationKoin()` | Access the current simulation's Koin from anywhere |

### Thread safety (JVM)

On the JVM the active Koin context is kept in an `InheritableThreadLocal`, so each thread that
runs a simulation has its own. The context is bound to the thread, not to the coroutine: it does
not follow a coroutine that moves to another dispatcher thread.

## Project Structure

```
kdisco/
├── kdisco-core/                   # simulation engine (Kotlin Multiplatform)
│   └── src/
│       ├── commonMain/            # the engine, all platforms
│       ├── commonTest/            # tests, worked examples (examples/), benchmarks
│       ├── jvmMain/ jsMain/ nativeMain/ nonJvmMain/   # platform actuals
│       ├── jvmTest/               # JVM-only test infrastructure
│       └── linuxX64Test/          # native validation test
├── kdisco-koin/                   # Koin integration (JVM)
│   └── src/
│       ├── commonMain/            # KoinProcess, KoinContinuous, koinSimulation DSL
│       ├── jvmMain/               # PlatformKoinContext (InheritableThreadLocal)
│       └── jvmTest/
└── docs/                          # SonarCloud notes, analyses, archive
```

## Building

```bash
./gradlew build                          # all modules, all enabled targets
./gradlew ktlintCheck detekt build       # what a pull request is gated on
./gradlew :kdisco-core:jvmTest :kdisco-koin:jvmTest
```

## Targets not yet enabled

`wasmJs`, `mingwX64`, the iOS targets and Android are prepared but commented out in
`kdisco-core/build.gradle.kts`.

## Acknowledgements

jDisco was originally written by **Keld Helsgaun** (Roskilde University, Denmark) and is based on the simulation concepts from the SIMULA programming language. The bedaHovorka fork modernised the build to Maven/GitHub Actions.

## License

Every source file carries a public-domain notice. The repository has no separate `LICENSE` file yet.
