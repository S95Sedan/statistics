# XCL and VIctory benchmarks

Offline shader translation and Direct3D 12 pipeline-state object (PSO) measurements across XCL, XSEmu, and VIctory-family builds.

[Download benchmark CSV](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/data/benchmarks.csv) (updated December 1, 2026 UTC)

## Compute pipelines

48 matching guest shaders. Timings include translation and native pipeline creation.

[![Cold and warm pipeline times and peak commit for 48 compute shaders](images/compute-pipelines.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/compute-pipelines.png)

## Shader translation

<details>
<summary><strong>Compute, graphics, and mesh results</strong></summary>

### Compute shaders (48 inputs)

[![Cold and warm compute shader translation times by build](images/translation-compute.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/translation-compute.png)

### Graphics shaders (8 inputs)

[![Cold and warm graphics shader translation times by build](images/translation-graphics.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/translation-graphics.png)

### Mesh shaders (4 inputs)

[![Cold and warm mesh shader translation times and coverage by build](images/translation-mesh.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/translation-mesh.png)

</details>

## Graphics and mesh pipelines

<details>
<summary><strong>Matched pairs and individual stage results</strong></summary>

### Matched shader pairs

One graphics pair and four mesh pairs use diagnostic pipeline states.

[![Cold and warm pipeline times and accepted pair counts](images/matched-pairs.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/matched-pairs.png)

### Individual shader stages

Eight graphics inputs and four mesh inputs use synthetic companion shaders.

[![Cold and warm graphics and mesh pipeline times with synthetic companions](images/stage-only-pipelines.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/stage-only-pipelines.png)

</details>

## Small compute workloads

Light, Median, and Extreme each use one shader. Mixed 12 uses twelve shaders.

<details>
<summary><strong>Pipeline creation results</strong></summary>

### Cold pipeline creation

[![Cold pipeline times for Light, Median, Extreme, and Mixed 12](images/latest-compute-cold.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/latest-compute-cold.png)

### Warm pipeline creation

[![Repeat pipeline times for Light, Median, Extreme, and Mixed 12](images/latest-compute-repeat.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/latest-compute-repeat.png)

</details>

<details>
<summary><strong>Translation results</strong></summary>

### Cold translation

[![Cold translation times for Light, Median, and Extreme](images/translation-range-cold.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/translation-range-cold.png)

### Warm translation

[![Repeat translation times for Light, Median, and Extreme](images/translation-range-repeat.png)](https://raw.githubusercontent.com/S95Sedan/statistics/refs/heads/main/images/translation-range-repeat.png)

</details>

## Methodology

- **Cache.** Cold runs start with a fresh application profile. The driver and operating system manage their own caches. The viewer marks repeats with unverified application-cache reuse.
- **Coverage.** PSO acceptance measures pipeline creation. The viewer marks partial coverage, unverified counts, errors, and timeouts.
- **Machine.** Windows 10 build 19044, GeForce RTX 5070 Ti, NVIDIA driver 32.0.16.1656. Peak commit measures the benchmark process's peak private committed memory.

The CSV contains 674 measurements, including the earlier 24-input compute pass. It includes executable hashes, pipeline counts, and configuration where recorded.
