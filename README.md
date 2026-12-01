# XCL and VIctory benchmark statistics

Offline shader translation and Direct3D 12 pipeline-state object (PSO) measurements across XCL, XSEmu, and VIctory-family builds. Updated **2026-12-01 UTC**.

[Compute pipelines](#compute-pipelines) · [Shader translation](#shader-translation) · [Graphics and mesh pipelines](#graphics-and-mesh-pipelines) · [Individual compute shaders](#individual-compute-shaders) · [Additional workloads](#additional-workloads) · [Methodology](#methodology) · [Download CSV](data/benchmarks.csv)

Times are displayed as **cold / repeat**. **†** marks unverified application-cache reuse. **—** marks a missing measurement.

## Compute pipelines

Each run processes **48 matched guest shaders**. Times include translation and native pipeline creation. Some builds generate additional PSOs for split shaders.

| Build | Cold / repeat (s) | Cold peak commit (MiB) |
| --- | ---: | ---: |
| main-xcl-test-3755279 | 18.360 (48 PSOs) / 0.384 (48 PSOs) | 712 |
| main-xcl-test-17cb496e | 16.738 (48 PSOs) / 0.352 (48 PSOs) | 678 |
| avatarmanz | 11.848 (48 PSOs) / 11.791† (48 PSOs) | 250 |
| belobug | 9.275 (partial 42/48) / — | 271 |
| cgbj | 11.684 (48 PSOs) / 11.757† (48 PSOs) | 262 |
| dexnom | 10.445 (48 PSOs) / 10.822† (48 PSOs) | 259 |
| kelvaroq | 10.812 (48 PSOs) / 10.873† (48 PSOs) | 264 |
| main | 80.661 (48 PSOs) / 0.949 (48 PSOs) | 1286 |
| main-xcl | 25.364 (48 PSOs) / 0.632 (48 PSOs) | 900 |
| polskagurom | 12.028 (48 PSOs) / 11.696† (48 PSOs) | 260 |
| victory-nvidia-923e38c | 11.884 (48 PSOs) / 11.749† (48 PSOs) | 269 |
| victory-nvidia-megafork | 12.203 (48 PSOs) / 11.894† (48 PSOs) | 249 |
| victory-scarlett | 12.614 (48 PSOs) / 11.886† (48 PSOs) | 268 |
| xcl-dev-b867fc6 | 25.952 (48 PSOs) / 0.592 (48 PSOs) | 856 |
| xcl-nvidia-dev-ba9d1f9 | 29.729 (48 PSOs) / 0.595 (48 PSOs) | 910 |
| xcl-nvidia-dev-ecc0bb5 | 32.131 (48 PSOs) / 0.584 (48 PSOs) | 964 |
| xsemu-1525c27 | Timed out (420 s) / — | 2710 |
| xsemu-5b3c5b7 | 50.550 (48 PSOs) / 0.679 (48 PSOs) | 718 |

## Shader translation

**48 compute**, **8 graphics**, or **4 mesh** inputs per run.

| Build | Compute (s) | Graphics (s) | Mesh (s) |
| --- | ---: | ---: | ---: |
| main-xcl-test-3755279 | 0.355 / 0.046 | 0.052 / 0.023 | 0.061 / 0.025 |
| main-xcl-test-17cb496e | 0.365 / 0.047 | 0.051 / 0.023 | 0.058 / 0.026 |
| avatarmanz | 3.290 / 0.239 | 0.227 / 0.224 | 0.246 / 0.217 |
| belobug | 0.861 (partial 42/48) / — | 0.028 / 0.028† | 0.035 / 0.030† |
| cgbj | 2.962 / 0.211 | 0.222 / 0.218 | 0.235 / 0.215 |
| dexnom | 1.640 / 1.715† | 0.028 / 0.029† | 0.033 / 0.030† |
| kelvaroq | 1.775 / 0.034 | 0.058 / 0.022 | 0.046 / 0.024 |
| main | 9.608 / 0.051 | 0.443 / 0.026 | 0.547 / 0.027 |
| main-xcl | 0.688 / 0.045 | 0.436 / 0.030 | 0.541 / 0.030 |
| polskagurom | 3.112 / 0.228 | 0.256 / 0.202 | 0.237 / 0.211 |
| victory-nvidia-923e38c | 3.133 / 0.224 | 0.246 / 0.217 | 0.245 / 0.198 |
| victory-nvidia-megafork | 3.280 / 0.220 | 0.236 / 0.219 | 0.245 / 0.207 |
| victory-scarlett | 3.496 / 0.224 | 0.250 / 0.212 | 0.237 / 0.211 |
| xcl-dev-b867fc6 | 1.092 / 0.230 | 0.223 / 0.203 | 0.678 (coverage unverified) / 0.210 (coverage unverified) |
| xcl-nvidia-dev-ba9d1f9 | 8.301 / 0.055 | 0.428 / 0.028 | 0.533 / 0.025 |
| xcl-nvidia-dev-ecc0bb5 | 8.174 / 0.059 | 0.421 / 0.027 | 0.578 / 0.028 |
| xsemu-1525c27 | Timed out (420 s) / — | 0.061 / 0.034 | 0.060 / 0.032 |
| xsemu-5b3c5b7 | 1.291 / 0.076 | 0.054 / 0.027 | 0.060 (coverage unverified) / 0.030 (coverage unverified) |

## Graphics and mesh pipelines

### Matched shader pairs

Each run uses one graphics pair or four mesh pairs with diagnostic pipeline states. Parentheses show how many pairs the driver accepted.

| Build | Graphics (s) | Mesh (s) |
| --- | ---: | ---: |
| main-xcl-test-3755279 | 0.452 (1/1) / 0.367 (1/1) | 0.389 (4/4) / 0.360 (4/4) |
| main-xcl-test-17cb496e | 0.440 (1/1) / 0.335 (1/1) | 0.401 (4/4) / 0.349 (4/4) |
| avatarmanz | 0.182 (1/1) / 0.180† (1/1) | 0.384 (partial 3/4) / 0.402† (partial 3/4) |
| belobug | 0.183 (1/1) / 0.183† (1/1) | 0.387 (partial 3/4) / 0.390† (partial 3/4) |
| cgbj | 0.198 (1/1) / 0.181† (1/1) | 0.409 (partial 3/4) / 0.403† (partial 3/4) |
| dexnom | 0.179 (1/1) / 0.180† (1/1) | 0.394 (partial 3/4) / 0.371† (partial 3/4) |
| kelvaroq | 0.189 (1/1) / 0.180† (1/1) | 0.401 (partial 3/4) / 0.430† (partial 3/4) |
| main | 0.513 (1/1) / 0.341 (1/1) | 1.827 (4/4) / 0.367 (4/4) |
| main-xcl | 0.460 (1/1) / 0.333 (1/1) | 1.665 (4/4) / 0.353 (4/4) |
| polskagurom | 0.181 (1/1) / 0.183† (1/1) | 0.406 (partial 3/4) / 0.409† (partial 3/4) |
| victory-nvidia-923e38c | 0.201 (1/1) / 0.179† (1/1) | 0.397 (partial 3/4) / 0.409† (partial 3/4) |
| victory-nvidia-megafork | 0.185 (1/1) / 0.184† (1/1) | 0.401 (partial 3/4) / 0.404† (partial 3/4) |
| victory-scarlett | 0.182 (1/1) / 0.175† (1/1) | 0.410 (partial 3/4) / 0.392† (partial 3/4) |
| xcl-dev-b867fc6 | 0.562 (1/1) / 0.390 (1/1) | 0.969 (4/4) / 0.405 (4/4) |
| xcl-nvidia-dev-ba9d1f9 | 0.605 (1/1) / — | Timed out / Timed out |
| xcl-nvidia-dev-ecc0bb5 | 0.524 (1/1) / 0.356 (1/1) | 1.768 (4/4) / 0.385 (4/4) |
| xsemu-1525c27 | 0.610 (1/1) / 0.386 (1/1) | 0.688 (4/4) / 0.408 (4/4) |
| xsemu-5b3c5b7 | 0.629 (1/1) / 0.394 (1/1) | 0.491 (4/4) / 0.421 (4/4) |

<details>
<summary>Stage-only pipelines with synthetic companions</summary>

These fixtures use eight graphics or four mesh inputs. Parentheses show how many stages the driver accepted.

| Build | Graphics (s) | Mesh (s) |
| --- | ---: | ---: |
| main-xcl-test-3755279 | 0.484 (8/8) / 0.356 (8/8) | 0.370 (4/4) / 0.342 (4/4) |
| main-xcl-test-17cb496e | 0.519 (8/8) / 0.339 (8/8) | 0.381 (4/4) / 0.335 (4/4) |
| avatarmanz | 1.273 / 1.241† | 1.020 / 0.993† |
| belobug | 1.291 / 1.218† | 0.962 / 1.003† |
| cgbj | 1.205 / 1.214† | 0.981 / 0.982† |
| dexnom | 1.242 / 1.224† | 0.988 / 1.045† |
| kelvaroq | 1.200 / 1.242† | 1.020 / 0.971† |
| main | 1.285 (8/8) / 0.338 (8/8) | 0.904 (4/4) / 0.347 (4/4) |
| main-xcl | 1.177 (8/8) / 0.347 (8/8) | 0.904 (4/4) / 0.354 (4/4) |
| polskagurom | 1.207 / 1.227† | 0.980 / 1.014† |
| victory-nvidia-923e38c | 1.277 / 1.192† | 1.013 / 1.013† |
| victory-nvidia-megafork | 1.261 / 1.262† | 1.064 / 1.006† |
| victory-scarlett | 1.230 / 1.225† | 1.026 / 1.014† |
| xcl-dev-b867fc6 | 0.843 (8/8) / 0.397 (8/8) | 1.428 (4/4) / 0.403 (4/4) |
| xcl-nvidia-dev-ba9d1f9 | Timed out / — | Timed out / — |
| xcl-nvidia-dev-ecc0bb5 | 1.244 (8/8) / 0.382 (8/8) | 0.951 (4/4) / 0.384 (4/4) |
| xsemu-1525c27 | 1.055 (8/8) / 0.409 (8/8) | 2.321 (4/4) / 0.406 (4/4) |
| xsemu-5b3c5b7 | 0.684 (8/8) / 0.395 (8/8) | 2.410 (4/4) / 0.418 (4/4) |

</details>

## Individual compute shaders

Light, median, and extreme each use one matched input. Median names the selected middle input.

### Translation and native pipeline creation

| Build | Light (s) | Median (s) | Extreme (s) |
| --- | ---: | ---: | ---: |
| main-xcl-test-3755279 | 0.222 (1 PSO) / 0.175 (1 PSO) | 0.218 (1 PSO) / 0.178 (1 PSO) | 14.597 (1 PSO) / 0.279 (1 PSO) |
| main-xcl-test-17cb496e | 0.215 (1 PSO) / 0.165 (1 PSO) | 0.223 (1 PSO) / 0.181 (1 PSO) | 12.496 (1 PSO) / 0.287 (1 PSO) |
| avatarmanz | 0.337 (1 PSO) / 0.320† (1 PSO) | 0.310 (1 PSO) / 0.325† (1 PSO) | 3.890 (1 PSO) / 3.651† (1 PSO) |
| belobug | 0.302 (1 PSO) / 0.288† (1 PSO) | 0.333 (1 PSO) / 0.305† (1 PSO) | 2.110 (1 PSO) / 2.047† (1 PSO) |
| cgbj | 0.320 (1 PSO) / 0.316† (1 PSO) | 0.312 (1 PSO) / 0.297† (1 PSO) | 3.926 (1 PSO) / 4.202† (1 PSO) |
| dexnom | 0.323 (1 PSO) / 0.314† (1 PSO) | 0.336 (1 PSO) / 0.324† (1 PSO) | 2.698 (1 PSO) / 2.630† (1 PSO) |
| kelvaroq | 0.318 (1 PSO) / 0.311† (1 PSO) | 0.311 (1 PSO) / 0.313† (1 PSO) | 2.564 (1 PSO) / 2.728† (1 PSO) |
| main | 0.304 (1 PSO) / 0.169 (1 PSO) | 0.265 (1 PSO) / 0.171 (1 PSO) | 66.519 (1 PSO) / 0.780 (1 PSO) |
| main-xcl | 0.211 (1 PSO) / 0.168 (1 PSO) | 0.223 (1 PSO) / 0.173 (1 PSO) | 18.510 (1 PSO) / 0.434 (1 PSO) |
| polskagurom | 0.310 (1 PSO) / 0.299† (1 PSO) | 0.306 (1 PSO) / 0.302† (1 PSO) | 4.115 (1 PSO) / 4.020† (1 PSO) |
| victory-nvidia-923e38c | 0.295 (1 PSO) / 0.299† (1 PSO) | 0.320 (1 PSO) / 0.302† (1 PSO) | 3.710 (1 PSO) / 3.959† (1 PSO) |
| victory-nvidia-megafork | 0.307 (1 PSO) / 0.290† (1 PSO) | 0.327 (1 PSO) / 0.321† (1 PSO) | 4.030 (1 PSO) / 4.001† (1 PSO) |
| victory-scarlett | 0.302 (1 PSO) / 0.299† (1 PSO) | 0.314 (1 PSO) / 0.302† (1 PSO) | 4.086 (1 PSO) / 4.299† (1 PSO) |
| xcl-dev-b867fc6 | 0.357 (1 PSO) / 0.266 (1 PSO) | 0.288 (1 PSO) / 0.247 (1 PSO) | 19.128 (1 PSO) / 0.439 (1 PSO) |
| xcl-nvidia-dev-ba9d1f9 | 0.266 (1 PSO) / 0.180 (1 PSO) | 0.264 (1 PSO) / 0.170 (1 PSO) | 20.933 (1 PSO) / 0.453 (1 PSO) |
| xcl-nvidia-dev-ecc0bb5 | 0.276 (1 PSO) / 0.179 (1 PSO) | 0.267 (1 PSO) / 0.175 (1 PSO) | 20.860 (1 PSO) / 0.460 (1 PSO) |
| xsemu-1525c27 | 0.233 (1 PSO) / 0.230 (1 PSO) | 0.259 (1 PSO) / 0.233 (1 PSO) | Timed out (420 s) / — |
| xsemu-5b3c5b7 | 0.268 (1 PSO) / 0.196 (1 PSO) | 0.274 (1 PSO) / 0.199 (1 PSO) | 32.070 (1 PSO) / 0.472 (1 PSO) |

<details>
<summary>Shader translation only</summary>

| Build | Light (s) | Median (s) | Extreme (s) |
| --- | ---: | ---: | ---: |
| main-xcl-test-3755279 | 0.028 / 0.023 | 0.025 / 0.021 | 0.153 / 0.038 |
| main-xcl-test-17cb496e | 0.026 / 0.022 | 0.027 / 0.022 | 0.181 / 0.039 |
| avatarmanz | 0.205 / 0.204 | 0.208 / 0.204 | 2.982 / 0.207 |
| belobug | 0.021 / 0.022† | 0.024 / 0.022† | 0.814 / 0.766† |
| cgbj | 0.210 / 0.206 | 0.215 / 0.206 | 3.238 / 0.210 |
| dexnom | 0.021 / 0.021† | 0.023 / 0.022† | 1.692 / 1.580† |
| kelvaroq | 0.026 / 0.020 | 0.034 / 0.020 | 1.641 / 0.021 |
| main | 0.073 / 0.023 | 0.073 / 0.023 | 2.843 / 0.050 |
| main-xcl | 0.026 / 0.022 | 0.028 / 0.023 | 0.476 / 0.038 |
| polskagurom | 0.212 / 0.208 | 0.217 / 0.198 | 3.309 / 0.212 |
| victory-nvidia-923e38c | 0.219 / 0.205 | 0.213 / 0.218 | 2.933 / 0.208 |
| victory-nvidia-megafork | 0.221 / 0.201 | 0.213 / 0.195 | 3.166 / 0.212 |
| victory-scarlett | 0.197 / 0.203 | 0.208 / 0.211 | 3.196 / 0.202 |
| xcl-dev-b867fc6 | 0.205 / 0.205 | 0.206 / 0.202 | 0.673 / 0.222 |
| xcl-nvidia-dev-ba9d1f9 | 0.067 / 0.023 | 0.076 / 0.023 | 2.533 / 0.048 |
| xcl-nvidia-dev-ecc0bb5 | 0.066 / 0.024 | 0.077 / 0.023 | 2.472 / 0.052 |
| xsemu-1525c27 | 0.033 / 0.024 | 0.039 / 0.025 | Timed out (420 s) / — |
| xsemu-5b3c5b7 | 0.037 / 0.026 | 0.036 / 0.025 | 0.845 / 0.067 |

</details>

## Additional workloads

<details>
<summary>Mixed 12 compute pipelines</summary>

| Build | Cold / repeat (s) | Cold peak commit (MiB) |
| --- | ---: | ---: |
| main-xcl-test-3755279 | 7.060 (12 PSOs) / 0.308 (12 PSOs) | 560 |
| main-xcl-test-17cb496e | 6.529 (12 PSOs) / 0.301 (12 PSOs) | 560 |
| avatarmanz | 3.016 (12 PSOs) / 2.893† (12 PSOs) | 252 |
| belobug | 2.943 (partial 8/12) / — | 234 |
| cgbj | 3.114 (12 PSOs) / 2.962† (12 PSOs) | 251 |
| dexnom | 2.949 (12 PSOs) / 2.964† (12 PSOs) | 244 |
| kelvaroq | 2.984 (12 PSOs) / 3.003† (12 PSOs) | 244 |
| main | 9.344 (12 PSOs) / 0.304 (12 PSOs) | 570 |
| main-xcl | Runtime error / — | 16384 |
| polskagurom | 2.979 (12 PSOs) / 3.004† (12 PSOs) | 251 |
| victory-nvidia-923e38c | 3.087 (12 PSOs) / 3.070† (12 PSOs) | 253 |
| victory-nvidia-megafork | 3.615 (12 PSOs) / 3.642† (12 PSOs) | 249 |
| victory-scarlett | 3.692 (12 PSOs) / 3.592† (12 PSOs) | 252 |
| xcl-dev-b867fc6 | 30.490 (12 PSOs) / 0.401 (12 PSOs) | 2719 |
| xcl-nvidia-dev-ba9d1f9 | 14.006 (12 PSOs) / 0.367 (12 PSOs) | 1203 |
| xcl-nvidia-dev-ecc0bb5 | 14.719 (12 PSOs) / 0.322 (12 PSOs) | 1203 |
| xsemu-1525c27 | 211.181 (12 PSOs) / 158.136 (12 PSOs) | 4926 |
| xsemu-5b3c5b7 | 206.377 (12 PSOs) / 1.206 (12 PSOs) | 4931 |

</details>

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

- **Machine.** Windows 10 build 19044, GeForce RTX 5070 Ti, NVIDIA driver 32.0.16.1656.
- **Selection.** Each workload shows the latest recorded session for that build. Cold and repeat results come from the same session. The CSV identifies the executable and configuration where available.
- **Cache.** Cold runs start with a fresh application profile. The operating system and driver manage their own caches, whose cold state is unverified.
- **Coverage.** PSO acceptance measures creation success. The tables mark partial coverage, unverified counts, errors, and timeouts. These measurements cover offline workloads.
- **Memory and units.** Peak commit is the child process's peak private committed memory. The CSV uses milliseconds for `_ms` and bytes for `_bytes`. Scratch is recorded in 32-bit words. Blank fields are unreported.

The [benchmark CSV](data/benchmarks.csv) contains **545 current observations** and **385 earlier observations**.
