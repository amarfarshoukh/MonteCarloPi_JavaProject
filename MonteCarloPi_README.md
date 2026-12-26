# MonteCarloPi — Parallel Monte Carlo Simulation in Java

**Estimating π with sequential and parallel computing**  
**Course:** Concurrent & Parallel Programming in Java · Lebanese University  
**Contributors:** Amar Masalkhi Farshoukh and Zainab Awada

## Overview

MonteCarloPi estimates the value of π through random sampling and compares three Java execution strategies: **sequential processing**, **parallel streams**, and the **Fork/Join framework**. The project demonstrates how parallelism can accelerate CPU-bound simulations while preserving statistically sound estimates.

## How it works

Random points `(x, y)` are sampled from the unit square `[0, 1] × [0, 1]`. A point falls inside the quarter-circle when:

```text
x² + y² ≤ 1
```

Because the quarter-circle occupies π/4 of the square's area, the estimate is:

```text
π ≈ 4 × (points inside quarter-circle / total points)
```

Larger samples generally reduce sampling error, although individual estimates fluctuate.

## Implementations

| Approach         | Java technique                     | Purpose                                           |
| ---------------- | ---------------------------------- | ------------------------------------------------- |
| Sequential       | Single-threaded loop               | Baseline execution time                           |
| Parallel Streams | `IntStream.parallel()`             | Concise data parallelism                          |
| Fork/Join        | `RecursiveTask` and `ForkJoinPool` | Explicit task partitioning and parallel execution |

The sequential implementation uses a fixed random seed (`42`), while the parallel implementations use `ThreadLocalRandom` to avoid sharing mutable random-generator state across workers.

## Benchmark results

The project report records the following representative measurements. Times and speed-ups depend on the machine, JVM, workload, and benchmarking setup.

| Sample size | Sequential | Parallel Streams |     Fork/Join |
| ----------: | ---------: | ---------------: | ------------: |
|  10 million |  625.03 ms |         81.47 ms |             — |
|  50 million | 3003.11 ms |        170.96 ms |     152.11 ms |
| 100 million | 6331.76 ms |        276.37 ms | **233.96 ms** |

At **100 million samples**, Fork/Join achieved approximately **27.06× speed-up** over the sequential baseline in the reported experiment. These are historical project results, not performance guarantees. The raw benchmarking workbook is `Book4.xlsx`.

## Project structure

```text
MonteCarloPi/
├── src/edu/pi/simulation/
│   ├── Main.java
│   ├── MonteCarloPiSequential.java
│   ├── MonteCarloPiParallelStreams.java
│   └── MonteCarloPiForkJoin.java
├── test/edu/pi/simulation/
│   └── MonteCarloPiTest.java
├── lib/                       # JUnit dependencies
├── .vscode/settings.json
├── Book4.xlsx                 # Benchmark workbook
└── Dockerfile
```

## Run the project

**Requirements:** Java 21 JDK. Run these commands from the repository root.

```bash
javac -cp "lib/*" -d bin src/edu/pi/simulation/*.java
java -cp "bin:lib/*" edu.pi.simulation.Main
```

On Windows PowerShell, replace `:` in the Java classpath with `;`:

```powershell
New-Item -ItemType Directory -Force bin | Out-Null
$sourceFiles = (Get-ChildItem src/edu/pi/simulation/*.java).FullName
javac -d bin $sourceFiles
java -cp bin edu.pi.simulation.Main
```

**Docker alternative:**

```bash
docker build -t montecarlo-pi .
docker run --rm montecarlo-pi
```

The Dockerfile uses Java 21 and starts `edu.pi.simulation.Main`.

## Testing and tools

The project includes **three JUnit 5 tests**, one per implementation, checking that a 10-million-point estimate is within `0.01` of `Math.PI`. The supplied tests do **not** cover invalid inputs or small sample sizes. Performance analysis used `System.nanoTime()`, VisualVM, Java Flight Recorder (JFR), and spreadsheet-based comparisons.

**Technology:** Java 21 · Parallel Streams · Fork/Join · JUnit 5 · Docker · Excel

## Project contributions

- **Amar Masalkhi Farshoukh:** Sequential and Parallel Streams implementations, benchmarking, testing, and technical documentation.
- **Zainab Awada:** Fork/Join implementation, profiling, visualization, and testing.

The project was developed collaboratively for the Concurrent & Parallel Programming in Java course.

## Notes

Parallel Monte Carlo results vary between runs because they rely on random sampling; the sequential version uses a fixed seed. Parallel performance also varies with CPU core count and execution environment. This repository documents an academic comparison, not a production-grade numerical library.
