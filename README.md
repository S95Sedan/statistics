# XCL and VIctory benchmark statistics

Offline shader translation and Direct3D 12 pipeline-state object (PSO) measurements across XCL, XSEmu, and VIctory-family builds. Data refreshed **2026-12-01 UTC**.

[Compute pipelines](#compute-pipelines) ? [Shader translation](#shader-translation) ? [Graphics and mesh pipelines](#graphics-and-mesh-pipelines) ? [Compute range](#compute-range) ? [Methodology](#methodology) ? [Download CSV](data/benchmarks.csv)

Select any screenshot to open it at full size.

## Compute pipelines

48 matching guest shaders. Timings include translation and native pipeline creation.

[![Desktop benchmark viewer showing cold and warm times and cold peak commit for the 48-shader compute workload](images/compute-pipelines.png)](images/compute-pipelines.png)

## Shader translation

<details>
<summary>Compute ? 48 inputs</summary>

[![Cold and warm compute shader translation times by build](images/translation-compute.png)](images/translation-compute.png)

</details>

<details>
<summary>Graphics ? 8 inputs</summary>

[![Cold and warm graphics shader translation times by build](images/translation-graphics.png)](images/translation-graphics.png)

</details>

<details>
<summary>Mesh ? 4 inputs</summary>

[![Cold and warm mesh shader translation times and coverage by build](images/translation-mesh.png)](images/translation-mesh.png)

</details>

## Graphics and mesh pipelines

<details>
<summary>Matched shader pairs</summary>

One graphics pair and four mesh pairs use diagnostic pipeline states.

[![Cold and warm matched graphics and mesh pipeline times and accepted pair counts](images/matched-pairs.png)](images/matched-pairs.png)

</details>

<details>
<summary>Individual stages with synthetic companions</summary>

Eight graphics inputs and four mesh inputs.

[![Cold and warm graphics and mesh pipeline times with synthetic companions](images/stage-only-pipelines.png)](images/stage-only-pipelines.png)

</details>

## Compute range

Light, Median, and Extreme each use one shader. Mixed 12 uses twelve shaders.

<details>
<summary>Cold PSO timings</summary>

[![Cold elapsed time for Light, Median, Extreme, and Mixed 12 compute PSOs](images/latest-compute-cold.png)](images/latest-compute-cold.png)

</details>

<details>
<summary>Repeat PSO timings</summary>

[![Repeat elapsed time for Light, Median, Extreme, and Mixed 12 compute PSOs](images/latest-compute-repeat.png)](images/latest-compute-repeat.png)

</details>

<details>
<summary>Translation only</summary>

**Cold**

[![Cold translation times for the Light, Median, and Extreme shaders](images/translation-range-cold.png)](images/translation-range-cold.png)

**Repeat**

[![Repeat translation times for the Light, Median, and Extreme shaders](images/translation-range-repeat.png)](images/translation-range-repeat.png)

</details>

## Methodology

- **Cache.** Cold runs start with a fresh application profile. The driver and operating system manage their own caches. The viewer marks repeats with unverified application-cache reuse.
- **Coverage.** PSO acceptance measures pipeline creation. The viewer marks partial coverage, unverified counts, errors, and timeouts.
- **Machine.** Windows 10 build 19044, GeForce RTX 5070 Ti, NVIDIA driver 32.0.16.1656. Peak commit measures the benchmark process's peak private committed memory.

The [CSV](data/benchmarks.csv) contains **545 current measurements** and **385 earlier measurements**, including the 24-input compute pass. It includes executable hashes, pipeline counts, and configuration where recorded.
