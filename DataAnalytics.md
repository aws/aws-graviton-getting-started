# Spark on Graviton

Apache Spark is a data processing framework widely used to extract information from large pools of data.
One main problem that affects performance is the straggler, where a long-running task slows down the entire cluster. Stragglers in Spark are usually caused by non-uniform distribution of work or data being skewed non uniformly across nodes, resulting in a single task taking up more work. Our goal should be to keep all the CPUs busy and not have a small set of cores executing long running tasks. Setting up a correct configuration depends on the dataset size, number of instances, core count/instance, and computational complexity.

Below are some general guidelines that can be referenced by users trying to improve overall application performance across Spark clusters. Since there is no one standard config set that works well in all cases, we advise users to benchmark real applications after following the below guidelines.

Spark runs on Graviton out of the box. This page covers the software baseline, Spark config, instance choice for shuffle, file format, and newer features that cut memory and CPU work.

## 1. Software baseline

Check these first. They matter more than any config flag.

**JDK 17 or 21.** Spark 4.0 requires JDK 17 or later ([SPARK-45315](https://issues.apache.org/jira/browse/SPARK-45315)). Use [Amazon Corretto](https://aws.amazon.com/corretto/). Corretto 11 and later use LSE atomics, which lowers GC and lock contention time on Graviton. More detail in [Java on Graviton](java.md).

If you are still on Spark 2 or Java 8, moving to a current Spark and Java 17 or later is the biggest improvement available. Do that before any tuning.

**Every native library needs an arm64 build.** A JAR that only ships an x86-64 `.so` either fails or falls back to slow Java code. This is the most common cause of slow Spark on Graviton.

| Library | arm64 | Notes |
|---|---|---|
| `zstd-jni` | yes (1.2.0+) | zstd shuffle and file compression |
| `lz4-java` | yes (1.4.0+) | default shuffle codec |
| `snappy-java` | yes (1.1.4+) | common Parquet/ORC codec |
| `rocksdbjni` | yes (7.4.3+ recommended) | Spark 4 shuffle service state store ([SPARK-45351](https://issues.apache.org/jira/browse/SPARK-45351)) |
| `netty-transport-native-epoll`, `netty-tcnative` | yes | shuffle transport, TLS |
| `hadoop-lzo` | **no** | use zstd, lz4, or snappy instead |
| `leveldbjni-all` | **no** | use the RocksDB shuffle service backend |

Full list: [Common JARs with native code](CommonNativeJarsTable.md). To check your own build:

```bash
unzip -q your-app.jar -d /tmp/jarcheck && find /tmp/jarcheck -name '*.so' -exec file {} \;
```

Every x86-64 `.so` should have an aarch64 one next to it. [Porting Advisor for Graviton](https://github.com/aws/porting-advisor-for-graviton) does this automatically for Maven and Gradle projects.

**Recent OS.** AL2023 is ideal. See [Operating Systems support](os.md).

## 2. Spark config

When using Amazon EMR to set up a Spark cluster, use the EMR defaults for configuration options. For cases that need specific tuning, see the [EMR Spark performance guide](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark-performance.html). The rest of this section applies to open-source Spark.

### Executors

Each Graviton vCPU is one full core, so a `c8g.16xlarge` has 64 cores. Memory per vCPU is 2 GiB on `c8g`, 4 GiB on `m8g`, and 8 GiB on `r8g`. Pick the family from how much memory each task needs. Then use 8 cores per executor (`spark.executor.cores`): in our testing, 8-core executors were slightly faster than 4- or 5-core ones at the same total core count. Pick a value that divides the node's core count evenly, so no cores sit idle.

Graviton holds throughput at high CPU utilization, so test under real load. A half-idle benchmark will understate it.

### Shuffle partitions

Most slow Spark jobs have one long task holding a stage open while other cores sit idle. The usual cause is uneven partition sizes. Two rules:

* keep each post-shuffle partition under ~200 MB
* make the partition count a multiple of total cluster cores, and start at 2-4x total cores

Too few partitions is the costly mistake: the heaviest queries slow down the most. Too many costs a little, from task overhead. With AQE on (below), a wrong starting count costs much less than it did on older Spark versions.

Benchmark results showing total execution time as the shuffle partition count varies. Measured on a Spark cluster with 128 vCPUs across 8 Graviton3 instances, running queries on a 1 TB TPC-DS dataset:

| `spark.sql.shuffle.partitions` | Execution time (mins) | %Diff |
|---|---|---|
| 10 | 175 | Baseline |
| 16 | 117 | -33% |
| 30 | 72 | -59% |
| 64 | 50 | -71% |
| 128 | 48 | -73% |
| 256 | 39 | -78% |
| 512 | 37 | -79% |
| 1024 | 35 | -80% |
| 2000 | 35 | -80% |

*Lower numbers are better, and negative % diff means faster. Benchmarked on Spark 3.3.0 with Java 17 using the spark-sql-perf framework from Databricks.*

### Let AQE do it instead

Adaptive Query Execution is on by default since Spark 3.2. It starts from a high partition count and merges small partitions at runtime, so you don't have to guess the right number. The starting count is `spark.sql.adaptive.coalescePartitions.initialPartitionNum`, or `spark.sql.shuffle.partitions` if that is not set. Setting either one to 2-4x total cores gives AQE room to work.

The settings that matter ([reference](https://spark.apache.org/docs/4.0.0/sql-performance-tuning.html#adaptive-query-execution)):

| Config | Default | What to do |
|---|---|---|
| `spark.sql.adaptive.enabled` | `true` (3.2+) | leave on |
| `spark.sql.adaptive.coalescePartitions.initialPartitionNum` | value of `spark.sql.shuffle.partitions` (200) | set to 2-4x total cores |
| `spark.sql.adaptive.advisoryPartitionSizeInBytes` | 64 MB | raise to 128-256 MB for large scans |
| `spark.sql.adaptive.coalescePartitions.parallelismFirst` | `true` | set `false` on a busy cluster to avoid many tiny tasks |
| `spark.sql.adaptive.skewJoin.enabled` | `true` | leave on; this is the direct fix for one slow task |

### Compression

`spark.io.compression.codec` is `lz4` by default. lz4 is cheapest on CPU. zstd produces less data for more CPU, which helps when the job is limited by network or disk rather than CPU. All three codecs (lz4, zstd, snappy) have arm64 native code.

### Memory

* Set `spark.memory.offHeap.enabled=true` and size `spark.memory.offHeap.size` if you use a native engine ([section 5](#5-native-execution-engines)).
* Spark 4 reports peak on-heap and off-heap memory per task ([SPARK-48628](https://issues.apache.org/jira/browse/SPARK-48628)). Use it to size executors instead of guessing.
* Thread stacks are 2 MB by default on arm64. With transparent huge pages set to `always`, each stack commits a full 2 MB page up front, which adds up across thousands of executor threads. See [Java on Graviton](java.md#java-stack-size).

## 3. Instance choice for shuffle

A shuffle writes blocks to local disk, then reads them over the network. So shuffle speed is limited by disk throughput, network bandwidth, or compression CPU. The instance suffix decides which limit you hit ([naming reference](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)):

| Suffix | Meaning | Helps with |
|---|---|---|
| `d` | local NVMe SSD | shuffle writes and spill |
| `n` | network and EBS optimized | the fetch phase |
| `b` | block storage optimized | shuffle and spill on EBS volumes |

Same core count (64 vCPU), from the EC2 instance type reference:

| Instance | Network | EBS bandwidth | EBS throughput / IOPS | Local NVMe |
|---|---|---|---|---|
| `c8g.16xlarge` | 30 Gbps | 20 Gbps | 2,500 MB/s / 80k | — |
| `c8gd.16xlarge` | 30 Gbps | 20 Gbps | 2,500 MB/s / 80k | 2 x 1900 GB |
| `c8gn.16xlarge` | **200 Gbps** | 40 Gbps | 5,000 MB/s / 160k | — |
| `c8gb.16xlarge` | 133 Gbps | **100 Gbps** | **12,500 MB/s / 480k** | — |
| `c9g.16xlarge` | 34 Gbps | 24 Gbps | 3,000 MB/s / 96k | — |
| `c9gd.16xlarge` | 34 Gbps | 24 Gbps | 3,000 MB/s / 96k | 1 x 3800 GB |
| `i8g.16xlarge` | 37.5 Gbps | 20 Gbps | 2,500 MB/s / 80k | 4 x 3750 GB |
| `i9g.16xlarge` | 100 Gbps | 20 Gbps | 2,500 MB/s / 80k | 8 x 1875 GB |

`m8gd`/`m8gn`/`r8gd`/`r8gn` follow the same pattern. The `n` and `b` variants exist on Graviton4. Graviton5 currently ships plain and `d` variants of `c9g`, `m9g`, and `r9g`, plus the storage-optimized `i9g`.

### Find the limit first

* **Spark UI:** high shuffle read blocked time means network. Large disk spill and slow writes mean storage.
* **On the node:** compare actual NVMe, EBS, and NIC throughput against the table above. Use [aperf or perf](Monitoring_Tools_on_Graviton.md).
* Small instance sizes burst above their baseline. A long shuffle stage settles at baseline.

### Then pick

* **Provision storage first. It matters most.** A single default gp3 volume (3,000 IOPS, 125 MB/s) is far below what these instances can do, and in our testing it made large jobs much slower. Spread shuffle across every disk on the node: list each volume in `spark.local.dir` (or `SPARK_LOCAL_DIRS`), or stripe them into one RAID0 volume. On EBS, provision IOPS and throughput up to the instance's EBS limit.
* **Once storage is provisioned properly, `d` and EBS perform about the same** for CPU-bound jobs. Choose `d` when you want fast local scratch without provisioning EBS, or when jobs spill heavily. Instance store is ephemeral, so use it for shuffle and spill only.
* **Pay for `n` only when fetches are slow.** For CPU-bound jobs the extra bandwidth helps a little. It helps a lot when the Spark UI shows long shuffle read blocked time. `c8gn.16xlarge` has 200 Gbps against 30 Gbps on `c8g.16xlarge`, at the same core count.
* **Use `b` when shuffle has to live on EBS.** `c8gb.16xlarge` gives 100 Gbps of EBS bandwidth and 480k IOPS.
* **Try the newest Graviton generation.** In our testing, moving to a newer generation gave a larger gain than any storage or network choice, once storage was provisioned properly.
* **Check bandwidth per core on large sizes.** At 48xlarge, `c9g` is 100 Gbps across 192 cores (0.52 Gbps/core); `c8gn` is 600 Gbps across 192 cores (3.1 Gbps/core).
* **Or shuffle less.** Broadcast joins, bucketing, partition pruning, and sketches ([section 6](#6-less-memory-and-cpu-with-sketches)) cut the data instead of paying for bandwidth.

[Apache Celeborn](https://celeborn.apache.org/) and Apache Uniffle move shuffle off the compute nodes entirely.

## 4. File format: Parquet or Vortex

Parquet is the default and works well. [Vortex](https://vortex.dev/) is a newer columnar format (Linux Foundation project, Apache-2.0) built for faster scans and random access. The file format has been stable since release 0.36.0.

The project's own [benchmarks](https://bench.vortex.dev/) report faster scans and writes than Parquet at similar compression, and much faster random access. Those are not Graviton measurements, so test on your own data.

**arm64 support is in the shipped JAR.** The Spark connector's `all` JAR bundles native libraries for Linux x86_64 **and aarch64**, so nothing needs building from source on Graviton.

| Artifact | Spark | Scala |
|---|---|---|
| `dev.vortex:vortex-spark-3.5_2.12` | 3.5.x | 2.12 |
| `dev.vortex:vortex-spark-3.5_2.13` | 3.5.x | 2.13 |
| `dev.vortex:vortex-spark-4.0_2.13` | 4.0.x to 4.3.x | 2.13 |

```bash
spark-shell --jars https://repo1.maven.org/maven2/dev/vortex/vortex-spark-4.0_2.13/VERSION/vortex-spark-4.0_2.13-VERSION-all.jar
```

Then `spark.read().format("vortex").load(path)`.

Things to know before trying it:

* **Use the `all` classifier.** `--packages` cannot select it and resolves the thin JAR, which fails at runtime.
* **Vortex files are not split internally**, so one file is one task. File sizing decides your parallelism, which matters most on instances with 96 or 192 cores. Parquet row groups give you splits inside a file; Vortex does not.
* Only files ending in `.vortex` are read; everything else in the directory is skipped.
* Schema merging reads one footer per file on the driver. Set `vortex.mergeSchema=false` or pass an explicit schema for large uniform datasets.
* Apache Iceberg support is listed as coming soon. If you need broad engine and catalog compatibility today, stay on Parquet.

See the [Vortex Spark guide](https://docs.vortex.dev/user-guide/spark).

## 5. Native execution engines

These plugins replace Spark's JVM execution with vectorized native code. Spark still plans and schedules the work. Operators the engine does not support fall back to the JVM, so you get a speedup per operator, not all or nothing. Both main options run on arm64.

Native engines are new to Spark and still change quickly. Test them on your own workload before using them in production.

**[Apache DataFusion Comet](https://datafusion.apache.org/comet/).** The easier one to try on Graviton: the release JAR on Maven Central includes the Linux arm64 native library. Needs JDK 17+.

```bash
$SPARK_HOME/bin/spark-shell \
  --packages org.apache.datafusion:comet-spark-spark4.1_2.13:<version> \
  --conf spark.plugins=org.apache.spark.CometPlugin \
  --conf spark.shuffle.manager=org.apache.spark.sql.comet.execution.shuffle.CometShuffleManager \
  --conf spark.comet.explain.fallback.enabled=true \
  --conf spark.memory.offHeap.enabled=true \
  --conf spark.memory.offHeap.size=<see below>
```

`spark.comet.explain.fallback.enabled=true` lists which operators fell back to the JVM, which usually explains a disappointing result. This is the name from Comet 1.0 onward. Older releases call it `spark.comet.explainFallback.enabled`, and 1.0+ still accepts the old name.

**[Apache Gluten](https://gluten.apache.org/) + [Velox](https://github.com/facebookincubator/velox).** Gluten supports arm64 and tests it in CI, running TPC-H and TPC-DS on arm64 runners. Arm contributed the arm64 support upstream, including Neoverse CPU detection ([Arm blog](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/spark-sql-arm64-gluten-velox)). The official release downloads (1.8.0) contain amd64 JARs only, so on arm64 either [build from source](https://github.com/apache/incubator-gluten/blob/main/docs/get-started/build-guide.md) or use the [nightly arm64 JARs](https://nightlies.apache.org/gluten/). Arm's [learning path](https://learn.arm.com/learning-paths/servers-and-cloud-computing/spark-velox-cobalt/setup-and-gluten/) walks through a source build. Gluten 1.8.0 supports Spark 3.4 through 4.2.

### Sizing memory for native engines

Both engines do their work in native memory outside the JVM heap, so the usual Spark memory split doesn't fit. Too little off-heap memory is the most common cause of failures.

* **Off-heap pool.** Set `spark.memory.offHeap.enabled=true` and give `spark.memory.offHeap.size` most of the executor's memory. A starting point for large jobs: about 25% of host memory for the JVM heap and 50% (Comet) or 60% (Gluten) for off-heap, divided by the number of executors on the host.
* **Overhead (Comet).** Some of Comet's native memory isn't counted against the off-heap pool and has to fit in `spark.executor.memoryOverhead`. Comet suggests `2g` for small executors. For large executors, raise `spark.executor.memoryOverheadFactor` (for example `0.2`) instead, because setting a fixed overhead replaces Spark's default rather than adding to it. Each executor logs a `Comet native memory usage` line every 10 seconds. Use it to size the overhead from real numbers. See [Comet memory tuning](https://datafusion.apache.org/comet/user-guide/latest/tuning/memory.html).
* **Gluten.** Gluten's guide uses `20g` as an example and says to raise it if you hit out-of-memory errors. An experimental option, `spark.gluten.memory.dynamic.offHeap.sizing.enabled=true`, sizes off-heap from `spark.executor.memory` for you. See [Gluten getting started](https://github.com/apache/incubator-gluten/blob/main/docs/get-started/getting-started.md) and [configuration](https://github.com/apache/incubator-gluten/blob/main/docs/Configuration.md).

**One Graviton note.** Prebuilt Comet JARs target Neoverse N1, so they use none of the newer Graviton features: Graviton3 is Neoverse V1 (SVE, bfloat16), Graviton4 is Neoverse V2, and Graviton5 adds a much larger cache. Rebuilding with `-mcpu=neoverse-v1` or `-mcpu=neoverse-v2` may help, at the cost of a binary that will not run on older cores. A Gluten source build detects Neoverse N1, N2, and V1 and adjusts its compiler flags, so build it on the instance family you plan to run. On Graviton4 and Graviton5, check which flags the build picked.

### Memory allocator

Native engines allocate most of their memory outside the JVM heap. They use the system allocator for this memory. The glibc allocator keeps free pages in per-thread arenas. As a result, an executor can hold much more memory than its data needs. Usually you do not see a decrease in speed. Usually the container memory limit stops the executor. The Gluten maintainers recommend jemalloc in place of glibc ([gluten#7397](https://github.com/apache/gluten/issues/7397)).

```bash
--conf spark.executorEnv.LD_PRELOAD=/lib/aarch64-linux-gnu/libjemalloc.so.2
```

Only `spark.executorEnv` sends an environment variable to the executors. The worker daemon starts the executors. Therefore the environment of your submit command does not go to the executors. Local mode ignores `spark.executorEnv`.

The path to the library is different on each distribution:

* Ubuntu arm64: `/lib/aarch64-linux-gnu/libjemalloc.so.2`
* AL2023: `/usr/lib64/libjemalloc.so.2`

Do not put a fixed path in your configuration. Use this command to find the path:

```bash
ldconfig -p | grep libjemalloc
```

**Results.** jemalloc decreases the peak memory of an executor. Usually it does not increase the speed. We did a test with a workload derived from TPC-DS. This workload was large enough to fill most of the off-heap pool. The peak memory of the Gluten and Velox executors decreased by approximately one third. The peak memory of the JVM-only executors decreased by a few percent. The query time also decreased by a few percent. Then we did the same test with a smaller workload. The smaller workload fits easily in the memory. In this test the query time increased by a small quantity. Therefore you must measure the query time for your workload. If memory limits your job, use jemalloc.

**Make sure that jemalloc is in use.** An incorrect path does not cause an error. The `LD_PRELOAD` variable stays set, but the allocator does not change. You cannot tell the difference between this condition and no benefit. Examine an executor while it operates:

```bash
grep -c libjemalloc /proc/<executor-pid>/maps
```

**Static thread-local storage on aarch64.** Thread-local storage (TLS) holds variables that are different for each thread. The dynamic linker reserves a block of static TLS when the process starts. It also reserves a small quantity for libraries that open later with `dlopen`. jemalloc keeps per-thread caches in TLS. Therefore jemalloc can use too much of this reserve. Then the engine cannot open a necessary library with `dlopen`. You get this error: `cannot allocate memory in static TLS block` ([gluten#9036](https://github.com/apache/gluten/issues/9036)). glibc reserves 512 bytes per thread for this by default. The `glibc.rtld.optional_static_tls` tunable increases the reserve ([glibc manual](https://sourceware.org/glibc/manual/latest/html_node/Dynamic-Linking-Tunables.html)):

```bash
--conf spark.executorEnv.GLIBC_TUNABLES=glibc.rtld.optional_static_tls=4096
```

We set this value in all of our jemalloc tests as a precaution, and we did not see the error. Use this setting for all the configurations that you compare. Use it for the glibc baseline also. Then the allocator is the only difference.

**How to tune jemalloc.** The Gluten maintainers name decay as the main jemalloc setting to tune ([gluten#7397](https://github.com/apache/gluten/issues/7397#issuecomment-2408443116)). Decay is how long jemalloc keeps freed pages before it returns them to the operating system. The defaults are `dirty_decay_ms` 10000 (10 seconds) and `muzzy_decay_ms` 0 ([jemalloc manual](https://jemalloc.net/jemalloc.3.html)). A shorter decay decreases resident memory, but it increases page faults and system calls. A longer decay does the opposite. Gluten does not recommend a specific value, so measure on your workload:

```bash
--conf spark.executorEnv.MALLOC_CONF=dirty_decay_ms:<milliseconds>,muzzy_decay_ms:<milliseconds>
```

Before trusting results, read the fallback list and check correctness. Decimals, timestamps, ANSI mode, and collations are where these engines differ from Spark. Both projects publish compatibility guides.

## 6. Less memory and CPU with sketches

Exact `COUNT(DISTINCT ...)`, exact quantiles, and exact top-k need memory proportional to the number of distinct values, and they shuffle that state around. This is what causes spill and forces jobs onto high-memory instances.

A sketch is a fixed-size summary instead. Memory per group is bounded, the shuffle payload is small, and you can store a sketch and merge it later rather than re-reading raw data.

| Spark | Functions | What it does |
|---|---|---|
| 3.5 | `hll_sketch_agg`, `hll_sketch_estimate`, `hll_union`, `hll_union_agg` | approximate distinct count ([Apache DataSketches](https://datasketches.apache.org/) HLL) |
| 4.0 | same, with `datasketches-java` updated 3.3.0 → 6.1.1 | — |
| 4.1 | `theta_sketch_agg`, `theta_sketch_estimate`, `theta_union_agg`, `theta_intersection_agg` | distinct counts plus set operations ([theta sketches](https://datasketches.apache.org/docs/Theta/ThetaSketches.html)) |
| 4.1 | `approx_top_k` and friends | top-k in bounded memory |

`approx_count_distinct` and `approx_percentile` still exist. The difference is that the newer functions give you the sketch as a value you can store in a column and merge later. Check the [function list for your Spark version](https://spark.apache.org/docs/4.1.0/sql-ref-functions-builtin.html) — the theta set operations changed between 4.1 and 4.2.

```sql
-- once per day: a few KB per group
CREATE TABLE daily_user_sketches AS
SELECT dt, country, hll_sketch_agg(user_id) AS users
FROM events GROUP BY dt, country;

-- the monthly rollup is a merge, not a re-scan
SELECT country, hll_sketch_estimate(hll_union_agg(users)) AS monthly_users
FROM daily_user_sketches
WHERE dt BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY country;
```

Background from Databricks, who did much of this work upstream:

* [Apache Spark + Apache DataSketches: sketch-based approximate distinct counting](https://www.databricks.com/blog/apache-spark-3-apache-datasketches-new-sketch-based-approximate-distinct-counting)
* [Approximate algorithms in Apache Spark: HyperLogLog and quantiles](https://www.databricks.com/blog/2016/05/19/approximate-algorithms-in-apache-spark-hyperloglog-and-quantiles.html) — accuracy and error bounds
* [Interactive audience analytics with Spark and HyperLogLog](https://www.databricks.com/blog/2015/10/13/interactive-audience-analytics-with-apache-spark-and-hyperloglog.html) — the store-and-merge pattern

Why this matters for instance choice: if peak task memory drops enough, the job may fit a compute-optimized instance (2 GiB/vCPU on `c8g`) instead of a memory-optimized one (8 GiB/vCPU on `r8g`), and the smaller shuffle feeds back into [section 3](#3-instance-choice-for-shuffle). Confirm with the Spark 4 peak task memory metrics before resizing.

Two other Spark 4 changes: shuffle checksums can use CRC32C ([SPARK-49459](https://issues.apache.org/jira/browse/SPARK-49459)), which arm64 does in hardware, and the shuffle service state store defaults to RocksDB, so check `rocksdbjni` is 7.4.3 or newer.

## 7. Measuring

* Benchmark your own queries. No config set is right for every workload.
* Load the cluster properly. See [Introduction to Benchmarking](perfrunbook/intro_to_benchmarking.md).
* Profile with [aperf](https://github.com/aws/aperf) (`--profile-java`), [async-profiler](https://github.com/async-profiler/async-profiler), or `perf`. Setup in [Java on Graviton](java.md#profiling-java-applications).
* Time spent in a pure-Java compression or hashing path usually means a missing arm64 `.so`.
