# buddhabrot-benchmarks

Buddhabrot fractal implementations in Blood, Odin, Roc, Rust, and Zig with benchmarking.

## Benchmark Results

### System Information

- Machine: Apple M1 Max
- OS: macOS 27.3.1
- Memory: 64GB

### Language Versions

- Blood `0.0.29` with `--release`
- Odin `dev-2026-12a` with `-o:speed`
- Roc `d73ea109cc2 on Tue Sep 9 10:23:53 UTC 2025` with `--optimize`
- Rust `1.93.0-nightly (1d60f9e07 2025-12-01)` with `--profile release`
- Zig `0.17.1` with `--release=fast`

### Results (1000×1000px, 1M samples)

| Command | Mean [ms]    | Min [ms] | Max [ms] | Relative    |
|:--------|-------------:|---------:|---------:|------------:|
| `Zig`   | 625.6 ± 0.8  | 624.8    | 626.5    | 1.00        |
| `Blood` | 642.6 ± 3.5  | 639.2    | 646.1    | 1.03 ± 0.01 |
| `Odin`  | 690.1 ± 2.2  | 687.6    | 691.9    | 1.10 ± 0.00 |
| `Roc`   | 827.6 ± 3.8  | 825.1    | 832.1    | 1.32 ± 0.01 |
| `Rust`  | 845.7 ± 1.5  | 844.7    | 847.5    | 1.35 ± 0.00 |

> [!NOTE]
> All implementations use standard library random number generators for fair comparison.
> The performance difference observed on macOS is likely due to Rust's `std::random` implementation using cryptographically secure random number generation via system calls,
> while other languages appear to use faster pseudo-random generators.

### Binary Sizes

| Language | Executable Size | Relative to Smallest |
|:---------|----------------:|:--------------------:|
| `Blood`  | 181K            | 1.00x                |
| `Odin`   | 260K            | 1.43x                |
| `Zig`    | 388K            | 2.14x                |
| `Rust`   | 425K            | 2.34x                |
| `Roc`    | 4.6M            | 25.83x               |

## Quick Start

### Prerequisites

* `just` (Task runner)
* `hyperfine` (Benchmarking)
* `mise` (Version manager - optional, for managing language versions)

### Basic Usage

```bash
# Build all implementations
just build-all

# Run comprehensive benchmark
just bench

# Build and test a specific implementation
just dev odin    # or blood, roc, rust, zig

# See all available commands
just --list
```

## Available Commands

### Benchmarking & Comparison

```bash
just bench      # Benchmark with statistics
just file-sizes # List binary sizes
```

### Building & Running

```bash
# All languages
just build-all   # Build all implementations
just clean       # Clean all build artifacts

# Individual languages
just build-blood   # Build Blood implementation
just run-blood     # Run Blood implementation
just dev blood     # Build and run Blood
just profile-blood # Profile Blood implementation

just build-odin   # Build Odin implementation
just run-odin     # Run Odin implementation
just dev odin     # Build and run Odin
just profile-odin # Profile Odin implementation

just build-roc   # Build Roc implementation
just run-roc     # Run Roc implementation
just dev roc     # Build and run Roc
just profile-roc # Profile Roc implementation

just build-rust   # Build Rust implementation
just run-rust     # Run Rust implementation
just dev rust     # Build and run Rust
just profile-rust # Profile Rust implementation

just build-zig   # Build Zig implementation
just run-zig     # Run Zig implementation
just dev zig     # Build and run Zig
just profile-zig # Profile Zig implementation
```
