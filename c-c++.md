# C/C++ on Graviton

### Enabling Arm Architecture Specific Features

TLDR: To target all current generation Graviton instances (Graviton2,
Graviton3, Graviton4, and Graviton5), use `-march=armv8.2-a`.

C and C++ code can be built for Graviton with a variety of flags, depending on
the goal. If the goal is to get the best performance for a specific generation,
select a flag from the table column "performance". If the goal is to get a good
compromise of feature availability and performance balanced across generations,
select the flag from the "balanced" column. If you want to target multiple
generations of Graviton, select the "balanced" flag for the oldest generation
planned for deployment, since code built for a newer generation may not run on
an older generation. On arm64 `-mcpu=` acts as both specifying the appropriate
architecture and tuning and it's generally better to use that vs `-march` if
you're building for a specific CPU.


CPU          | Flag (performance)    | Flag (balanced)           | GCC version      | LLVM version
-------------|-----------------------|---------------------------|------------------|---------------
Graviton2    | `-mcpu=neoverse-n1` ¹ | `-march=armv8.2-a`        | GCC-9            | Clang/LLVM 10+
Graviton3(E) | `-mcpu=neoverse-v1`   | `-mcpu=neoverse-512tvb` ² | GCC 11           | Clang/LLVM 14+
Graviton4    | `-mcpu=neoverse-v2`   | `-mcpu=neoverse-512tvb` ² | GCC 13 ³         | Clang/LLVM 16+
Graviton5    | `-mcpu=neoverse-v3`   | `-mcpu=neoverse-512tvb` ² | GCC 15 ³         | Clang/LLVM 19+

¹ Requires GCC-9 or later (or GCC-7 for Amazon Linux 2); otherwise we suggest
using `-mcpu=cortex-a72`

² If your compiler doesn't support `neoverse-512tvb`, please use the Graviton2
tuning.

³ `-mcpu=neoverse-v2` and `-mcpu=neoverse-v3` have been back-ported into the
GCC-11 distributed with Amazon Linux 2023.

For some applications, it may be necessary to support a broad range of Arm64
targets while still making use of more advanced features such as LSE (Large
System Extensions) or SVE (Scalable Vector Extension). For this case choose a
more conservative build flag, such as `-march=armv8-a` and make use of runtime
CPU support detection of features such as SVE. You can enable runtime detection
and use of LSE atomics instructions by adding the additional compiler flag,
`-moutline-atomics`.

### Compilers

Newer compilers provide better support and optimizations for Graviton processors.
We have seen 15% better performance on Graviton2 when using gcc-10 instead of Amazon Linux 2 system's compiler gcc-7.
When possible please use the latest compiler version available on your system.
The table shows GCC and LLVM compiler versions available in Linux distributions.
Starred version marks the default system compiler.

Distribution    | GCC                  | Clang/LLVM
----------------|----------------------|-------------
Amazon Linux 2023  | 11*, 14           | 15*, 18
Amazon Linux 2  | 7*, 10               | 7, 11*
Ubuntu 24.04    | 9, 10, 11, 12, 13*, 14 | 14, 15, 16, 17, 18*
Ubuntu 22.04    | 9, 10, 11*, 12       | 11, 12, 13, 14*
Ubuntu 20.04    | 7, 8, 9*, 10         | 6, 7, 8, 9, 10, 11, 12
Ubuntu 18.04    | 4.8, 5, 6, 7*, 8     | 3.9, 4, 5, 6, 7, 8, 9, 10
Debian10        | 7, 8*                | 6, 7, 8
Red Hat EL8     | 8*, 9, 10            | 10
SUSE Linux ES15 | 7*, 9, 10            | 7


### Large-System Extensions (LSE)

All Graviton processors after Graviton1 have support for the Large-System Extensions (LSE)
which was first introduced in vArmv8.1. LSE provides low-cost atomic operations which can
improve system throughput for CPU-to-CPU communication, locks, and mutexes.
The improvement can be up to an order of magnitude when using LSE instead of
load/store exclusives.

POSIX threads library needs LSE atomic instructions.  LSE is important for
locking and thread synchronization routines.  The following systems distribute
a libc compiled with LSE instructions:
- Amazon Linux 2
- Amazon Linux 2023
- Ubuntu 18.04 (needs `apt install libc6-lse`)
- Ubuntu 20.04
- Ubuntu 22.04
- Ubuntu 24.04

The compiler needs to generate LSE instructions for applications that use atomic
operations.  For example, the code of databases like PostgreSQL contain atomic
constructs; c++11 code with std::atomic statements translate into atomic
operations.  GCC's `-march=armv8.2-a` flag enables all instructions supported by
Graviton2, including LSE.  To confirm that LSE instructions are created,
the output of `objdump` command line utility should contain LSE instructions:
```
$ objdump -d app | grep -i 'cas\|casp\|swp\|ldadd\|stadd\|ldclr\|stclr\|ldeor\|steor\|ldset\|stset\|ldsmax\|stsmax\|ldsmin\|stsmin\|ldumax\|stumax\|ldumin\|stumin' | wc -l
```
To check whether the application binary contains load and store exclusives:
```
$ objdump -d app | grep -i 'ldxr\|ldaxr\|stxr\|stlxr' | wc -l
```

### Floating-point atomic updates

LSE provides single-instruction atomic adds for integers (`ldadd`, `stadd`), but Graviton processors, up to and including Graviton5, have no atomic add instruction for floating-point values. A floating-point atomic update, such as `#pragma omp atomic` on a `double` or `std::atomic<double>::fetch_add`, therefore compiles to a retry loop: load the old value, add, try to store the sum with a compare-and-swap (`cas`, or `casal` with `std::atomic`'s default ordering), and start again if another thread changed the value in between. Compilers use the same kind of loop on x86, which also has no floating-point atomic add.

For example, GCC 15 with `-O3 -mcpu=neoverse-v3` (or the GCC 14 package in Amazon Linux 2023) compiles `#pragma omp atomic` followed by `y[idx[i]] += v[i]` on a `double` array to:
```
ldr   x2, [x0]          // load the current value
fmov  d30, x2
mov   x3, x2
fadd  d30, d31, d30     // add
fmov  x8, d30
cas   x3, x8, [x0]      // store only if the value has not changed
cmp   x2, x3
b.ne  <retry>           // another thread changed it: try again
```
while the same update on a `long` array is a single `ldadd`.

The loop gives correct results, but each update takes several dependent instructions, and more attempts when other threads update the same value, so loops that do one floating-point atomic update per element can be limited by it. For example, the [RAJA Performance Suite](https://github.com/LLNL/RAJAPerf) kernel `NODAL_ACCUMULATION_3D`, where each zone adds a value to its 8 corner nodes with OpenMP atomics, reaches 23 to 24% of STREAM Triad bandwidth on Graviton5 (built with GCC 11.5), and 23% on an AMD Zen 5 system, by the suite's own byte count.

When a hot loop scatters floating-point values with atomics, consider restructuring it so that each output is written by only one thread:
* Gather instead of scatter. Build the inverse map once (for each output, the list of inputs that contribute to it, in compressed sparse row form) and let each thread sum the contributions to the outputs it owns. No atomics are needed and the summation order is fixed, so results are the same on every run and for any thread count. They can differ from the atomic version in the last bits, as atomic runs already differ from each other.
* Private accumulation. Give each thread its own copy of the output, or of the part it updates, and add the copies together at the end. This works well when the output is small. OpenMP array reductions (`reduction(+: x[:n])`) do this directly.
* Coloring. Split the inputs into groups that never update the same output, and process one group at a time without atomics.

```c++
// Scatter with atomics: every zone adds into its 8 nodes
#pragma omp parallel for
for (int z = 0; z < nzones; ++z)
  for (int k = 0; k < 8; ++k) {
    #pragma omp atomic
    x[node_of_zone[8*z + k]] += val[z];
  }

// Gather: every node sums its own zones (zone_offsets and zones_of_node built once)
#pragma omp parallel for
for (int n = 0; n < nnodes; ++n) {
  double sum = 0.0;
  for (int j = zone_offsets[n]; j < zone_offsets[n+1]; ++j)
    sum += val[zones_of_node[j]];
  x[n] += sum;
}
```

To find floating-point atomic loops in an application, look for `fadd` next to `cas` or `casal` in the hot functions of `perf annotate` or `objdump -d` output. With `-moutline-atomics` the compare-and-swap is a call to an `__aarch64_cas8_*` helper. The LSE `objdump` check above counts these loops as LSE instructions.

### Porting codes with SSE/AVX intrinsics to NEON

When programs contain code with x64 intrinsics, the following procedure can help
to quickly obtain a working program on Arm, assess the performance of the
program running on Graviton processors, profile hot paths, and improve the
quality of code on the hot paths.

To quickly get a prototype running on Arm, one can use
https://github.com/DLTcollab/sse2neon a translator of x64 intrinsics to NEON.
sse2neon provides a quick starting point in porting performance critical codes
to Arm.  It shortens the time needed to get an Arm working program that then
can be used to extract profiles and to identify hot paths in the code.  A header
file `sse2neon.h` contains several of the functions provided by standard x64
include files like `xmmintrin.h`, only implemented with NEON instructions to
produce the exact semantics of the x64 intrinsic.  Once a profile is
established, the hot paths can be rewritten directly with NEON intrinsics to
avoid the overhead of the generic sse2neon translation.

### Signed vs. Unsigned char
The C standard doesn't specify the signedness of char. On x86 char is signed by
default while on Arm it is unsigned by default. This can be addressed by using
standard int types that explicitly specify the signedness (e.g. `uint8_t` and `int8_t`)
or compile with `-fsigned-char`.
When using the `getchar` function, instead of the commonly used but incorrect:
 
```
char c;
while((c = getchar()) != EOF) {
    // Do something with the character c
}
// Assume we have reached the end of file here
```

you should use an `int` type and the standard function `feof` and `ferror` to
check for the end of file, as follows:

```
int c;

while ((c = getchar()) != EOF) {
    // Do something with the character c
}
// Once we get EOF, we should check if it is actually an EOF or an error

if (feof(stdin)) {
    // End of file has been reached
} else if (ferror(stdin)) {
    // Handle the error (check errno, etc)
}
```

### Using Arm instructions to speed-up Machine Learning

Graviton2 and later processors been optimized for performance and power efficient machine learning by enabling [Arm dot-product instructions](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/exploring-the-arm-dot-product-instructions) commonly used for Machine Learning (quantized) inference workloads, and enabling [Half precision floating point - \_float16](https://developer.arm.com/documentation/100067/0612/Other-Compiler-specific-Features/Half-precision-floating-point-intrinsics) to double the number of operations per second, reducing the memory footprint compared to single precision floating point (\_float32), while still enjoying large dynamic range.

### Using SVE

The scalable vector extensions (SVE) require both a new enough tool-chain to
auto-vectorize to SVE (GCC 11+, LLVM 14+) and a 4.15+ kernel that supports SVE.
One notable exception is that Amazon Linux 2 with a 4.14 kernel doesn't support SVE;
please upgrade to a 5.4+ AL2 kernel.  Graviton3, Graviton4, and Graviton5 support SVE, earlier Gravitons do not.

### Floating-point reproducibility across architectures

IEEE 754 basic operations (add, subtract, multiply, divide, square root) are correctly rounded and therefore identical on Graviton and x86. For well-defined finite results, the last bit can still differ, and the two usual causes are both settings you control rather than properties of the silicon:

* Contraction. The compiler can fuse `a * b + c` into a single fused multiply-add (FMA) with one rounding instead of two. GCC and Clang contract by default when the target has the instruction. FMA is in the base arm64 instruction set, so the compiler contracts on Graviton by default; at the x86-64-v2 target that Amazon Linux 2023 defaults to there is no FMA instruction to fuse into. Building both sides with `-ffp-contract=off` removes this difference. Contraction can also change the outcome of code that is sensitive to rounding, such as a test with tight reference values or a root finder that checks for a sign change. For example, built with GCC's default contraction on Graviton5, the validation step of the [Laghos](https://github.com/CEED/Laghos) proxy application stopped with "bisection: no sign change" until its exact-solution file (`sedov/sedov_sol.cpp`) was built with `-ffp-contract=off`. Setting the flag on only the affected files keeps fused multiply-add (FMA) everywhere else.
* The math library. `exp`, `log`, `erf` and other elementary functions are recommended but not required by IEEE 754 to be correctly rounded, so glibc's implementations can differ in the last bit between architectures. This is outside your compiler flags; it is managed through your choice of library, and glibc is adopting correctly rounded routines from the CORE-MATH project.

One case is a genuine property of the silicon, and it is the exception to the above: the NaN bit pattern from an invalid operation (such as `0.0/0.0` or `inf - inf`) is architecture-defined, so x86 and Graviton can produce different NaN encodings. This does not change a well-defined numeric result, but a comparison that hashes raw output bytes will see it, so guard inputs against invalid operations or compare NaNs by value.

For a runnable demonstration that measures the size and origin of these differences on a closed-form pricing kernel, and a method you can apply to your own code, see the [numerical validation sample](sample-code/numerical-validation/). It builds the same source on an x86 and a Graviton instance, compares every result, and reports the differences against tolerances you set.

### Using Arm instructions to speed-up common code sequences
The Arm instruction set includes instructions that can be used to speedup common
code sequences. The table below lists common operations and links to code sequences:

Operation | Description
----------|------------
[crc](sample-code/crc.c) | Graviton processors support instructions to accelerate both CRC32 which is used by Ethernet, media and compression and CRC32C (Castagnoli) which is used by filesystems.
