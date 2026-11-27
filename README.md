# XCL and VIctory benchmark statistics

Offline shader translation and Direct3D 12 pipeline-state object (PSO) measurements across XCL, XSEmu, and VIctory-family builds. This snapshot uses the latest comparable measurement for each selected build and workload as of **2026-11-27 UTC**. Each build has one entry per benchmark table.

[Compute pipelines](#compute-pipelines) · [Shader translation](#shader-translation) · [Graphics and mesh pipelines](#graphics-and-mesh-pipelines) · [Individual compute shaders](#individual-compute-shaders) · [Additional workloads](#additional-workloads) · [Methodology](#methodology) · [CSV data](data/benchmarks.csv)

## Compute pipelines

This pass processes **48 matched guest shaders**. Times are actual elapsed process time, including translation and pipeline creation. Native counts show the work each implementation did. Some XCL workloads generate a whole-program PSO and additional split-piece PSOs.

| Build | Cold (s) | Repeat (s) | Cold peak commit (MiB) |
| --- | ---: | ---: | ---: |
| main-xcl-test | 135.196 (162 PSOs) | 3.519 (162 PSOs) | 689 |
| main-xcl | 239.875 (190 PSOs) | 5.016 (190 PSOs) | 878 |
| main | Timeout (300 s limit) | — | 1748 |
| xcl-nvidia-dev | Timeout (300 s limit) | — | 2238 |
| xsemu | Timeout (300 s limit) | — | 820 |
| kelvaroq | 39.703 (48 PSOs) | 39.188† (48 PSOs) | 491 |
| dexnom | 39.891 (48 PSOs) | 40.328† (48 PSOs) | 487 |
| cgbj | 40.891 (48 PSOs) | 40.984† (48 PSOs) | 483 |
| victory-scarlett | 40.922 (48 PSOs) | 40.875† (48 PSOs) | 498 |
| victory-nvidia-megafork | 41.094 (48 PSOs) | 41.203† (48 PSOs) | 492 |
| polskagurom | 40.688 (48 PSOs) | 41.172† (48 PSOs) | 497 |
| avatarmanz | 40.203 (48 PSOs) | 40.390† (48 PSOs) | 497 |
| belobug | 39.250 (43 PSOs, partial 43/48) | — | 418 |

The latest main-xcl-test run used scratch-slot reuse. All 48 inputs completed, and the repeat supplied 162 cached native blobs. The largest captured scratch request was 78.63 KiB per workgroup.

## Shader translation

These passes request shader translation for **48 compute**, **8 graphics**, or **8 mesh** inputs. Native pipeline acceptance is covered in the pipeline tables.

| Build | Compute cold (s) | Compute repeat (s) | Graphics cold (ms) | Graphics repeat (ms) | Mesh cold (ms) | Mesh repeat (ms) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| main-xcl-test | 4.882 | 0.099 | 148.6 | 24.9 | 145.9 | 25.3 |
| main-xcl | 4.953 | 0.094 | 4406.0 | 63.0 | 3328.0 (unverified count) | 63.0 (unverified count) |
| main | 175.890 | 0.063 | 4406.0 | 47.0 | 3656.0 (unverified count) | 47.0 (unverified count) |
| xcl-nvidia-dev | 216.266 | 0.094 | 4296.0 | 63.0 | 3375.0 (unverified count) | 31.0 (unverified count) |
| xsemu | 6.297 (partial 47/48) | 1.750 (partial 47/48) | 250.0 (partial 7/8) | 79.0 (partial 7/8) | 234.0 (partial, count unverified) | 94.0 (partial, count unverified) |
| kelvaroq | 4.797 | 0.031 | 78.0 | 16.0 | 94.0 | 31.0 |
| dexnom | 4.516 | 4.640† | 63.0 | 63.0† | 62.0 | 63.0† |
| cgbj | 5.407 | 0.219 | 266.0 | 188.0 | 265.0 | 235.0 |
| victory-scarlett | 5.469 | 0.219 | 265.0 | 203.0 | 281.0 | 203.0 |
| victory-nvidia-megafork | 5.281 | 0.218 | 266.0 | 219.0 | 250.0 | 203.0 |
| polskagurom | 5.437 | 0.218 | 250.0 | 203.0 | 266.0 | 218.0 |
| avatarmanz | 5.438 | 0.234 | 282.0 | 219.0 | 266.0 | 219.0 |
| belobug | 4.891 (partial 43/48) | — | 62.0 | 63.0† | 47.0 | 62.0† |

## Graphics and mesh pipelines

### Matched shader pairs

Each build processes **one graphics pair** and **four mesh pairs** using its diagnostic pipeline state. Parentheses give accepted pairs out of the expected total. The runs include process and device setup.

| Build | Graphics cold (s) | Graphics repeat (s) | Mesh cold (s) | Mesh repeat (s) |
| --- | ---: | ---: | ---: | ---: |
| main-xcl-test | 0.446 (1/1) | 0.338 (1/1) | 0.662 (4/4) | 0.404 (4/4) |
| main-xcl | 0.539 (1/1) | 0.330 (1/1) | 22.517 (4/4) | 0.435 (4/4) |
| main | 0.474 (1/1) | 0.350 (1/1) | 23.833 (4/4) | 0.427 (4/4) |
| xcl-nvidia-dev | 0.537 (1/1) | 0.383 (1/1) | 23.226 (4/4) | 0.486 (4/4) |
| xsemu | 0.665 (1/1) | 0.406 (1/1) | Timeout (61.682 s) | Timeout (62.107 s) |
| kelvaroq | 0.172 (1/1) | 0.188† (1/1) | 1.890 (partial 3/4) | 1.859† (partial 3/4) |
| dexnom | 0.203 (1/1) | 0.172† (1/1) | 1.859 (partial 3/4) | 1.922† (partial 3/4) |
| cgbj | 0.219 (1/1) | 0.172† (1/1) | 2.000 (partial 3/4) | 1.985† (partial 3/4) |
| victory-scarlett | 0.235 (1/1) | 0.172† (1/1) | 1.984 (partial 3/4) | 1.969† (partial 3/4) |
| victory-nvidia-megafork | 0.203 (1/1) | 0.187† (1/1) | 2.000 (partial 3/4) | 2.016† (partial 3/4) |
| polskagurom | 0.203 (1/1) | 0.188† (1/1) | 2.016 (partial 3/4) | 1.969† (partial 3/4) |
| avatarmanz | 0.297 (1/1) | 0.203† (1/1) | 2.125 (partial 3/4) | 1.969† (partial 3/4) |
| belobug | 0.218 (1/1) | 0.187† (1/1) | 2.000 (partial 3/4) | 1.985† (partial 3/4) |

<details>
<summary>Stage-only pipelines with synthetic companions</summary>

Each stage uses eight guest inputs. The diagnostic supplies synthetic companion shaders where required.

| Build | Graphics cold (s) | Graphics repeat (s) | Mesh cold (s) | Mesh repeat (s) |
| --- | ---: | ---: | ---: | ---: |
| main-xcl-test | 1.151 (8/8) | 0.340 (8/8) | 0.466 (8/8) | 0.373 (8/8) |
| main-xcl | Unsupported | — | Unsupported | — |
| main | Unsupported | — | Unsupported | — |
| xcl-nvidia-dev | Unsupported | — | Unsupported | — |
| xsemu | Unsupported | — | Unsupported | — |
| kelvaroq | 1.672 (8/8) | 1.672† (8/8) | 2.656 (8/8) | 2.641† (8/8) |
| dexnom | 1.656 (8/8) | 1.640† (8/8) | 2.609 (8/8) | 2.625† (8/8) |
| cgbj | 1.641 (8/8) | 1.672† (8/8) | 2.796 (8/8) | 2.735† (8/8) |
| victory-scarlett | 1.625 (8/8) | 1.609† (8/8) | 2.750 (8/8) | 2.672† (8/8) |
| victory-nvidia-megafork | 1.672 (8/8) | 1.703† (8/8) | 2.719 (8/8) | 2.781† (8/8) |
| polskagurom | 1.672 (8/8) | 1.625† (8/8) | 2.766 (8/8) | 2.797† (8/8) |
| avatarmanz | 1.656 (8/8) | 1.656† (8/8) | 2.687 (8/8) | 2.750† (8/8) |
| belobug | 1.687 (8/8) | 1.672† (8/8) | 2.657 (8/8) | 2.656† (8/8) |

</details>

## Individual compute shaders

Light, median, and extreme are three selected inputs. Each column compares the same input across builds. “Median” names the middle input.

<details open>
<summary>Translation and native pipeline creation</summary>

| Build | Light cold (s) | Light repeat (s) | Median cold (s) | Median repeat (s) | Extreme cold (s) | Extreme repeat (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| main-xcl-test | 0.192 (1 PSO) | 0.167 (1 PSO) | 0.875 (1 PSO) | 0.185 (1 PSO) | 14.309 (13 PSOs) | 0.485 (13 PSOs) |
| main-xcl | 0.203 (1 PSO) | 0.312‡ (1 PSO) | 1.469 (1 PSO) | 0.218‡ (1 PSO) | 31.781 (16 PSOs) | 0.765‡ (16 PSOs) |
| main | 0.219 (1 PSO) | 0.187‡ (1 PSO) | 3.532 (1 PSO) | 0.204‡ (1 PSO) | Timeout (60 s limit) | Timeout (45.109 s) |
| xcl-nvidia-dev | 0.250 (1 PSO) | 0.172‡ (1 PSO) | 4.391 (1 PSO) | 0.219‡ (1 PSO) | Timeout (60 s limit) | Timeout (45.094 s) |
| xsemu | 0.266 (1 PSO) | 0.282‡ (1 PSO) | 9.672 (1 PSO) | 9.672‡ (1 PSO) | 1.781 (0 PSOs, partial 0/1) | 1.922†‡ (0 PSOs, partial, count unverified) |
| kelvaroq | 0.344 (1 PSO) | 0.344†‡ (1 PSO) | 0.391 (1 PSO) | 0.422†‡ (1 PSO) | 3.828 (1 PSO) | 4.156†‡ (1 PSO) |
| dexnom | 0.312 (1 PSO) | 0.344†‡ (1 PSO) | 0.406 (1 PSO) | 0.422†‡ (1 PSO) | 3.984 (1 PSO) | 4.375†‡ (1 PSO) |
| cgbj | 0.312 (1 PSO) | 0.375†‡ (1 PSO) | 0.422 (1 PSO) | 0.437†‡ (1 PSO) | 4.187 (1 PSO) | 4.703†‡ (1 PSO) |
| victory-scarlett | 0.297 (1 PSO) | 0.312†‡ (1 PSO) | 0.422 (1 PSO) | 0.407†‡ (1 PSO) | 4.047 (1 PSO) | 4.234†‡ (1 PSO) |
| victory-nvidia-megafork | 0.328 (1 PSO) | 0.312†‡ (1 PSO) | 0.422 (1 PSO) | 0.438†‡ (1 PSO) | 4.078 (1 PSO) | 4.265†‡ (1 PSO) |
| polskagurom | 0.281 (1 PSO) | 0.328†‡ (1 PSO) | 0.422 (1 PSO) | 0.438†‡ (1 PSO) | 4.141 (1 PSO) | 4.343†‡ (1 PSO) |
| avatarmanz | 0.328 (1 PSO) | 0.297†‡ (1 PSO) | 0.422 (1 PSO) | 0.422†‡ (1 PSO) | 4.140 (1 PSO) | 4.140†‡ (1 PSO) |
| belobug | 0.312 (1 PSO) | 0.328†‡ (1 PSO) | 0.438 (1 PSO) | 0.437†‡ (1 PSO) | 3.890 (1 PSO) | 4.219†‡ (1 PSO) |

</details>

<details>
<summary>Shader translation only</summary>

| Build | Light cold (s) | Light repeat (s) | Median cold (s) | Median repeat (s) | Extreme cold (s) | Extreme repeat (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| main-xcl-test | 0.027 | 0.023 | 0.046 | 0.022 | 0.556 | 0.029 |
| main-xcl | 0.015 | 0.156‡ | 0.047 | 0.031‡ | 0.656 | 0.047‡ |
| main | 0.062 | 0.031‡ | 1.110 | 0.031‡ | 17.031 | 0.047‡ |
| xcl-nvidia-dev | 0.046 | 0.031‡ | 1.282 | 0.032‡ | 19.968 | 0.031‡ |
| xsemu | 0.031 | 0.032‡ | 0.109 | 0.032‡ | 1.641 (partial 0/1) | 1.750†‡ (partial, count unverified) |
| kelvaroq | 0.016 | 0.031‡ | 0.031 | 0.031‡ | 0.563 | 0.016‡ |
| dexnom | 0.016 | 0.015†‡ | 0.031 | 0.032†‡ | 0.687 | 0.640†‡ |
| cgbj | 0.219 | 0.234‡ | 0.219 | 0.219‡ | 0.828 | 0.219‡ |
| victory-scarlett | 0.219 | 0.234‡ | 0.219 | 0.203‡ | 0.875 | 0.219‡ |
| victory-nvidia-megafork | 0.203 | 0.250‡ | 0.234 | 0.235‡ | 0.797 | 0.234‡ |
| polskagurom | 0.187 | 0.235‡ | 0.219 | 0.234‡ | 0.844 | 0.218‡ |
| avatarmanz | 0.219 | 0.235‡ | 0.219 | 0.234‡ | 0.797 | 0.203‡ |
| belobug | 0.016 | 0.016†‡ | 0.016 | 0.031†‡ | 0.812 | 0.797†‡ |

</details>

## Additional workloads

<details>
<summary>24-input compute pass and upstream XSEmu smoke check</summary>

These earlier cold measurements use smaller corpora than the 48-input comparison.

| Build | Guest inputs | Translation cold (s) | PSO cold (s) |
| --- | ---: | ---: | ---: |
| main-xcl | 24 | 2.250 | 102.781 (83 PSOs) |
| main | 24 | 72.016 | 199.328 (24 PSOs) |
| xcl-nvidia-dev | 24 | 85.812 | Timeout (300 s limit) |
| xsemu | 24 | 2.735 | Timeout (300 s limit) |
| kelvaroq | 24 | 2.047 | 18.906 (24 PSOs) |
| dexnom | 24 | 2.016 | 18.109 (24 PSOs) |
| cgbj | 24 | 2.406 | 19.000 (24 PSOs) |
| victory-scarlett | 24 | 2.437 | 18.109 (24 PSOs) |
| victory-nvidia-megafork | 24 | 2.390 | 18.703 (24 PSOs) |
| polskagurom | 24 | 2.454 | 19.891 (24 PSOs) |
| avatarmanz | 24 | 2.359 | 19.343 (24 PSOs) |
| belobug | 24 | 2.594 (partial 22/24) | 19.781 (22 PSOs, partial 22/24) |
| xsemu-upstream | 1 | 0.047 | 0.235 (1 PSO) |

</details>

## Methodology

- **Machine.** Windows 10 build 19044, GeForce RTX 5070 Ti, NVIDIA display driver 32.0.16.1656.
- **Snapshot.** Each workload uses the latest comparable measurement available in its selected benchmark mode. These benchmarks were recorded in several sessions, so the measured binary and configuration can vary by workload. The CSV records the selected configuration, session, and hashes where available. Repetitions in the same session appear individually in the CSV and as a median in the tables.
- **Cache.** Cold starts with a fresh application profile. Repeat columns show a second invocation. **†** marks a repeat where the guard still saw an empty application cache. **‡** marks a replay in a separate profile that restored files when available. The operating system and driver manage their own caches. Their cold state was unverified.
- **Coverage.** Partial results, unverified counts, unsupported workloads, and timeouts are marked inline. **—** means no measurement was available. Pipeline acceptance measures creation success. Rendered output and in-game performance are outside this benchmark.
- **Memory.** Peak commit is the child process's peak private committed memory. The CSV separately reports resident working set, sampled GPU memory, cache sizes, and scratch allocation where they were measured.
- **Units.** Table units appear in the headers. CSV time fields ending in <code>_ms</code> are milliseconds, fields ending in <code>_bytes</code> are bytes, and scratch is recorded in 32-bit words. A blank CSV value means the runner did not report that measurement.

The [benchmark CSV](data/benchmarks.csv) contains **385 observations** from the displayed workloads. It includes timings, coverage counts, cache state, memory, and the measured configuration where available.
