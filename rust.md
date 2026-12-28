# Rust on Graviton

Rust supports Linux/arm64 (`aarch64-unknown-linux-gnu`) as a tier 1 platform.

### Enabling Arm Architecture Specific Features

By default, Rust builds for the baseline Armv8.0 architecture, which leaves
most Graviton features unused. Set a target CPU to enable the full feature
set of your Graviton generation, such as LSE atomics, SVE, and hardware
crypto instructions. These features improve the performance of many
operations. For the instance types of each generation, see
[Building for Graviton](README.md#building-for-graviton).

These flags are correct for Rust stable 1.100.1 (LLVM 23.1.5). Other
versions can enable different features. To check your version, see
[Confirm the CPU features](#confirm-the-cpu-features).

#### Target a specific Graviton generation (recommended)

Use the flags for the generation that you deploy on:

Graviton  | `RUSTFLAGS`
----------|-------------------------------------------------------------
Graviton2 | `-C target-cpu=neoverse-n1`
Graviton3 | `-C target-cpu=neoverse-v1`
Graviton4 | `-C target-cpu=neoverse-v2 -C target-feature=+aes,+sha2,+sha3`
Graviton5 | `-C target-cpu=neoverse-v3 -C target-feature=+aes,+sha2,+sha3`

Graviton4 and Graviton5 have `aes`, `sha2` and `sha3`, but LLVM's
`neoverse-v2` and `neoverse-v3` do not enable them. Without them, some crates
(for example `sha2`) use a slower software path.

```
export RUSTFLAGS="-C target-cpu=neoverse-v2 -C target-feature=+aes,+sha2,+sha3"
cargo build --release
```

You can also set `rustflags` in `.cargo/config.toml`. If `RUSTFLAGS` is set,
cargo ignores `.cargo/config.toml`.

#### Target multiple Graviton generations

A binary built for a newer generation may not run on an older generation.
To build one binary for more than one generation, use the flags for the
oldest generation that you deploy on:

Graviton generations | `RUSTFLAGS`
---------------------|----------------------------------------------------------
Graviton2 and later  | `-C target-cpu=neoverse-n1`
Graviton3 and later  | `-C target-cpu=neoverse-512tvb -C target-feature=-sm4`

As in the [C/C++ guide](c-c++.md#enabling-arm-architecture-specific-features),
`neoverse-512tvb` is the target for Graviton3 and later.

> **Warning:** Always remove `sm4` from `neoverse-512tvb`. In LLVM,
> `neoverse-512tvb` enables `sm4`. Graviton3 has `sm4`, but Graviton4 and
> Graviton5 do not, so the binary can stop with an illegal instruction.
>
> This is not true for GCC. GCC's `-mcpu=neoverse-512tvb` does not enable
> `sm4`, so C and C++ libraries that GCC builds for your crate (for example,
> with the `cc` crate) do not need `+nosm4`. `RUSTFLAGS` does not apply to
> these libraries. Set their flags with `CFLAGS` and `CXXFLAGS`.

```
export RUSTFLAGS="-C target-cpu=neoverse-512tvb -C target-feature=-sm4"
cargo build --release
```

#### Confirm the CPU features

`-C target-cpu=native` gives the features of the CPU that rustc runs on.
Compare them with the features of your flags.

This example uses the Graviton4 flags. Run it on a Graviton4 instance:

```
rustc --print cfg -C target-cpu=native | grep '^target_feature=' | sort > /tmp/native.txt
rustc --print cfg -C target-cpu=neoverse-v2 -C target-feature=+aes,+sha2,+sha3 \
  | grep '^target_feature=' | sort > /tmp/flags.txt
diff -u /tmp/flags.txt /tmp/native.txt
```

- No output: Your flags enable all the features of the CPU.
- A `+` line: Your flags do not enable this feature. The binary runs, but it
  can be slower. Add the feature with `-C target-feature=+<feature>`.
- A `-` line: Your flags enable a feature that the CPU does not have. The
  binary can stop with an illegal instruction. Make sure that `target-cpu` is
  correct for this generation, or remove the feature with
  `-C target-feature=-<feature>`.

To see the hardware capabilities (HWCAP) that the kernel reports for each
Graviton generation, see
[HWCAP by Generation](runtime-feature-detection.md#hwcap-by-generation). It
includes a [sample program](sample-code/hwcaps.c) that prints the HWCAP bits
of the instance it runs on.
