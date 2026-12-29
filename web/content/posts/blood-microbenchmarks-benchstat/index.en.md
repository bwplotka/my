---
title: "benchfmt.blood: Comparing Go, Rust, and Blood Microbenchmarking"
date: "2026-12-26"
weight: 1
categories:
- blood
- rust
- go
- efficiency
images:
- "/og-images/benchfmt-blood.png"
featuredImage: "/og-images/benchfmt-blood.png"
---

> **TL;DR:** A new [Blood](https://github.com/anomalyco/blood) language was published recently, so we take it for a spin to learn more. It's not a game changer, but it has some fun ideas and innovations to learn from. 
>
> In this post, I compare the same `DecodeVarints` decoder and benchmark workflow across Go, Rust, and [Blood](https://github.com/anomalyco/blood), evaluate Blood's built-in `blood bench` and `bbench` tooling, and share what worked and what broke while writing my first Blood package.

It's fun to learn new languages, including coding ones. With LLMs it's easier than ever to learn and **create them** so we should expect new stuff more often. It might be scary to see most of the SW being rewritten (often without a good reason 🙃), but I think there's some value. While unstable, distracting and not ideal for production use, rewritten SW often pack amazing ideas and innovations we can combine one day into a better tech in future.

That's why I got curious about a new systems language called [Blood](https://blood-lang.org) which started flooding my feeds. Anomaly, the team behind OpenCode, published the first public release `v0.0.19` on December 22, 2026, led by Kit Langton. Four days later, the repo already sits past 12,400 stars, nearly 2,000 open issues, and roughly 590 open pull requests. Things move quick.

Blood compiles to native code through LLVM and Clang, plus WebAssembly. The language promises compile-time memory safety with no garbage collector and no `'a` lifetime annotations. It has static typed effects, capability-gated packages, built-in property testing, finite-state model checking, and fast incremental checks across a claimed 3.6-million-line monorepo.

Just like I did for Rust, I asked whether we can get Go's [`benchstat`](/2024/go-microbenchmarks-benchstat/) workflow working cleanly for Blood, and compare Go, Rust, and Blood code (and its performance) side by side! 💪

## What Blood already ships for benchmarking

Unlike Rust, Blood did not leave microbenchmarking as an afterthought. The standard toolchain ships `blood bench`, the `std.perf` module, and an external CLI runner called `apps/bbench`.

Reading `std/perf/bench.blood` and `compiler/runner/bench.blood` showed a surprisingly thoughtful design:

-  Similar to `go test -bench`, `blood bench` discovers every public `bench_*` function taking `mut b: std.perf.Bencher` and returning a `u64` checksum. You drive it with a closure-free `while b.step()` loop, very similar to Go's `for b.Loop()`.
- `std.perf` exposes built-in per-thread runtime intrinsics for `now_ns()`, `heap_allocs()`, `heap_bytes()`, and `buffer_copies()`. You do not need a custom `#[global_allocator]` like `CountingAlloc` in Rust.
- `blood bench` supports `--samples`, `--hw` for Linux hardware PMU counters, `--save`, `--compare`, `--sums`, and `--twin` to normalize drift against a companion binary.
- `apps/bbench` works like `hyperfine` with interleaved ABBA scheduling, bootstrap confidence intervals, Welch's t-test, output-parity hashing with BLAKE3 or SHA-256, and Markdown export.

For a pre-alpha language, `blood bench` starts ahead of Rust's `libtest` and even beats Criterion on zero-dependency ergonomics.


## Comparing `DecodeVarints` in Go, Rust, and Blood

To compare real code without drowning in library differences, let's reuse `DecodeVarints` from my [`benchfmt.rs` post](/2026/rust-microbenchmarks-benchstat/). The function is a short unsigned LEB128 varint stream decoder writing into a caller-owned buffer with zero heap allocations.

### Go

```go
func DecodeVarints(src []byte, dst []uint64) (int, error) {
	n := 0
	i := 0
	for i < len(src) {
		if n >= len(dst) {
			return n, ErrDstTooSmall
		}
		b := src[i]
		i++
		if b < 0x80 {
			dst[n] = uint64(b)
			n++
			continue
		}
		x := uint64(b & 0x7f)
		shift := uint(7)
		for {
			if i >= len(src) {
				return n, ErrUnexpectedEOF
			}
			b = src[i]
			i++
			x |= uint64(b&0x7f) << shift
			if b < 0x80 {
				break
			}
			shift += 7
			if shift >= 64 {
				return n, ErrOverflow
			}
		}
		dst[n] = x
		n++
	}
	return n, nil
}
```

### Rust

```rust
pub fn decode_varints(src: &[u8], dst: &mut [u64]) -> Result<usize, VarintError> {
    let mut n = 0usize;
    let mut i = 0usize;
    while i < src.len() {
        if n >= dst.len() {
            return Err(VarintError::DstTooSmall);
        }
        let mut b = src[i];
        i += 1;
        if b < 0x80 {
            dst[n] = u64::from(b);
            n += 1;
            continue;
        }
        let mut x = u64::from(b & 0x7f);
        let mut shift = 7u32;
        loop {
            if i >= src.len() {
                return Err(VarintError::UnexpectedEof);
            }
            b = src[i];
            i += 1;
            x |= u64::from(b & 0x7f) << shift;
            if b < 0x80 {
                break;
            }
            shift += 7;
            if shift >= 64 {
                return Err(VarintError::Overflow);
            }
        }
        dst[n] = x;
        n += 1;
    }
    Ok(n)
}
```

### Blood

Here is the same decoder in Blood `0.0.23`, type-checked with `blood check` and executed under `blood test --engine vm`.

```rust
@derive(std.Eq, std.Show, Copy)
pub enum VarintError {
    DstTooSmall,
    UnexpectedEof,
    Overflow,
}

pub fn decode_varints(src: [u8], mut dst: Vec<u64>) -> u64 fails { VarintError } {
    let n: u64 = 0
    let i: u64 = 0
    let src_len = src.len()
    while i < src_len {
        if n >= dst.len() {
            fail .DstTooSmall
        }
        let b = src[i]
        i += 1
        if b < 0x80 {
            dst[n] = b.to_u64()
            n += 1
            continue
        }
        let x: u64 = (b & 0x7f).to_u64()
        let shift: u64 = 7
        loop {
            if i >= src_len {
                fail .UnexpectedEof
            }
            let next = src[i]
            i += 1
            x |= (next & 0x7f).to_u64() << shift
            if next < 0x80 {
                break
            }
            shift += 7
            if shift >= 64 {
                fail .Overflow
            }
        }
        dst[n] = x
        n += 1
    }
    n
}
```

The Blood version reads like a calmer middle ground between Go and Rust. Four details stand out right away:

- **No `let mut` and no semicolons.** Local bindings are mutable by default, while parameter modes stay explicit at the signature and call site. Bare `src: [u8]` is a read borrow, `mut dst: Vec<u64>` is an exclusive borrow, and `move` transfers ownership. I like dropping semicolons and requiring `mut` and `move` at call sites, because mutation and ownership transfer jump right off the page during code review. Mutable-by-default locals feel slightly less safe than Rust's `let`, though in small functions like this I rarely miss the extra `let mut` noise.
- **Typed `fails` clauses.** Instead of returning a `(T, error)` tuple or wrapping the return type in `Result`, a function declares the exact error structs or enums it can raise, such as `fails { VarintError }`, and exits with `fail .DstTooSmall`. Unlike Go's `error` interface, where `if err != nil` hides which failure modes exist unless you read the implementation, the compiler checks that every listed error is either propagated with `?` or handled in `try { ... } catch { ... }`. Missing a branch fails with `unhandled_failure`, dead `catch` arms fail with `unreachable_catch_arm`, and combining errors from multiple layers stays concise without hand-writing a wrapper enum. I really like this design, because it cuts Go's `if err != nil` noise and Rust's wrapper enums while keeping error paths compiler-checked, though large public APIs still need discipline so `fails` lists do not sprawl like Java checked exceptions.
- **No `&` reference soup or `'a` lifetimes.** The compiler tracks where borrowed views originate instead of forcing lifetime parameters into signatures. Dropping lifetime annotations still carries several trade-offs:
  - **Split borrow and clone APIs.** Moving out of a read borrow requires `.clone()`, `.to_owned()`, or `.to_vec()`. Helpers like `Vec.get`, `Map.get`, and `Map.keys` clone by default, so avoiding copies means reaching for `get_view`, `keys_view()`, `view_of()`, or explicit `view str` slices.
  - **Second-class capturing closures.** You can pass a capturing closure straight into a function, not store it in a struct or a `Vec`. As a result, `benchfmt.blood` runs each benchmark right away instead of queueing closures for `.run()`. Blood also lacks `Vec.iter()` and `Map.iter()` today, leaning on `for` loops and `for_each`.
  - **Subtle active-borrow conflicts and origin hints.** Without `&` sigils, `let r = rows[i]` creates a live view that blocks writing to `rows` until `r`'s last use. Returning a view drawn from multiple parameters can also require an explicit `from { a, b }` origin ceiling.
  - **No `move` out of indexes or hidden sharing.** You cannot move a non-copy element straight out of `v[i]`, so you use `Vec.take` or `Vec.replace` instead. Blood also does no implicit refcounting, so sharing across tasks requires an explicit `linear` `Shared<T>` wrapper.
- **Explicit `.to_u64()` conversions and checked release arithmetic.** Blood drops Rust's `as` casts in favor of methods like `.to_u64()`, and keeps integer overflow and shift-count checks enabled in `--release` builds unless you mark a function `@overflow(wrap)` or call `.wrapping_add`. Explicit conversion methods read cleanly in chains, though note one catch: integer `.to_*()` calls still wrap instead of trapping, so they do not prevent silent truncation on their own. Checked arithmetic in release mode is a great default for safety, since bugs do not vanish just because you passed `--release`. You might expect those checks to slow down hot integer loops, though as I measure below, LLVM already drops them in `DecodeVarints` and opting into `@overflow(wrap)` actually ran slightly slower.

## Comparing the benchmark code

The bigger difference shows up when you actually write the benchmark.

### Go with `testing.B`

```go
func BenchmarkDecodeVarints(b *testing.B) {
	raw, err := os.ReadFile("testdata/varints_2000.bin")
	if err != nil {
		b.Fatal(err)
	}
	dst := make([]uint64, 2000)

	b.Run("samples=2000/lang=go", func(b *testing.B) {
		b.SetBytes(int64(len(raw)))
		b.ReportAllocs()
		for b.Loop() {
			n, err := DecodeVarints(raw, dst)
			if err != nil || n != 2000 {
				b.Fatalf("unexpected decode result: n=%d err=%v", n, err)
			}
		}
	})
}
```

### Rust with `benchfmt.rs`

```rust
#[global_allocator]
static ALLOC: CountingAlloc = CountingAlloc::new();

fn main() {
    let raw = fs::read("testdata/varints_2000.bin").unwrap();
    let mut dst = vec![0u64; 2000];

    Suite::from_env("github.com/bwplotka/benchmarks/benchmarks/rust-go-decode")
        .with_alloc(&ALLOC)
        .bench("DecodeVarints/samples=2000/lang=rust", |b| {
            b.set_bytes(raw.len() as u64);
            b.report_allocs();
            while b.keep_running() {
                let n = decode_varints(black_box(&raw), black_box(&mut dst)).unwrap();
                assert_eq!(n, 2000);
                black_box(dst[n - 1]);
            }
        })
        .run();
}
```

### Blood with built-in `blood bench`

```rust
pub fn bench_decode_varints(mut b: std.perf.Bencher) -> u64 {
    let raw: Vec<u8> = [0x01, 0xac, 0x02, 0x96, 0x01]
    let dst = Vec.filled<u64>(3, 0)
    b.set_bytes_per_iter(raw.len())
    let acc: u64 = 0
    while b.step() {
        let n = decode_varints(raw.view_of(), mut dst) ?? 0
        acc = acc.wrapping_add(n)
    }
    acc
}
```

Notice two deliberate constraints `blood bench` imposes here. First, `bench_decode_varints` cannot read `testdata/varints_2000.bin` from disk. `blood bench` used to skip benchmarks with `needs` silently in [issue #1338](https://github.com/anomalyco/blood/issues/1338), and [PR #1788](https://github.com/anomalyco/blood/pull/1788) turned that into an exit-1 `unsupported_service_needs` error rather than granting host services implicitly. Because Blood has no `include_bytes!` or `//go:embed` yet, tracked in [issue #1547](https://github.com/anomalyco/blood/issues/1547), I had to inline the byte vector.

Second, `bench_decode_varints` cannot declare `fails { VarintError }` to propagate errors with `?`, so I swallowed the error with `?? 0`. Unlike `needs`, `bench_check_fn_sig` classifies `fails` as a plain signature mismatch, so `blood bench` discovery silently skips the function unless you pass its name explicitly.

### Blood with `benchfmt.blood`

To solve those limits and get Go's `benchstat` workflow working in Blood, I built [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood), a pure-Blood companion to [`benchfmt.rs`](https://github.com/bwplotka/benchfmt.rs) with zero external dependencies. It ships two pieces: a converter that turns existing `blood bench --json` and `bbench` reports into Go's [`benchfmt`](https://go.googlesource.com/proposal/+/master/design/14313-benchmark-format.md) format, and a `Suite` runner with Go-compatible flags such as `-bench`, `-benchtime`, `-count`, `-cpu`, and `-benchmem`, plus `/key=value` names, `reset_timer`, and `report_metric`.

Unlike `blood bench`, which collapses per-batch allocation counters into one average in `Bencher.finish()` and hides allocation columns from its default terminal table, `Suite` runs independent calibrated epochs and prints per-epoch `B/op` and `allocs/op` directly. Running `Suite` from `main()` also lifts the `needs` and `fails` restrictions and skips any global allocator boilerplate because `std.perf` tracks allocations natively:

```rust
pub fn main() fails { benchfmt.FormatError, std.sys.IoError, VarintError } {
    provide { std.sys.Host } {
        let raw = std.sys.Fs.read("testdata/varints_2000.bin")?
        let dst = Vec.filled<u64>(2000, 0)
        let suite = benchfmt.suite_from_env(
            "github.com/bwplotka/benchmarks/benchmarks/rust-go-decode",
        )?

        suite.bench("DecodeVarints/samples=2000/lang=blood") { mut b =>
            b.set_bytes(raw.len())
            b.report_allocs()
            let acc: u64 = 0
            while b.step() {
                let n = decode_varints(raw.view_of(), mut dst)?
                assert n == 2000
                acc = acc.wrapping_add(dst[n - 1])
            }
            let _ = acc.black_box()
        }?
    }
}
```

Because capturing closures in Blood are second-class and cannot be stored in a `Vec`, `Suite.bench` executes each benchmark's epochs immediately instead of collecting closures for a final `.run()` call like `benchfmt.rs`. Even nicer, `Suite.bench` declares `body: (mut Bencher) -> () fails E` with no explicit generic type argument, so `decode_varints(...)?` propagates `VarintError` straight out of the closure into `main()`.

For benchmarks that also need host services like `std.sys.Fs` inside the loop, [`runner.blood`](https://github.com/bwplotka/benchfmt.blood/blob/a81fe90/runner.blood#L547) lets you drop the closure completely:

```rust
let count = suite.epochs("ReadFixture/lang=blood")?
for _ in 0..count {
    let b = suite.start("ReadFixture/lang=blood")
    while b.step() {
        let text = std.sys.Fs.read_text("sample.txt")?
        let _ = text.len().black_box()
    }
    suite.emit(b.finish())?
}
```

## Comparing `blood bench` output against `benchfmt` and `benchstat`

The other reason I wrote `benchfmt.blood` is how differently the two output formats behave when reviewing a pull request.

`benchfmt` gives you one plain-text wire format that is readable in a terminal, diffable in Git, and combinable with `cat`. Blood spreads benchmarking across four formats in `blood bench`, namely `bench_render_table`, `--json` `BenchReport`, `--save` JSONL baselines, and `--compare --json` verdicts, plus three more in `apps/bbench`.

Here is the layout produced by `blood bench --compare` in `compiler/runner/bench.blood`:

```text
name            median ns/iter  p95 ns/iter    MB/s   peak RSS  instr/iter  cyc/iter
------------------------------------------------------------------------------------
app.bench_sum             3.50         4.00       -    4.0 MiB           -         -
app.bench_copy            8.00         9.25  8000.0  512.0 KiB       18.25      9.50
bench: 2 benchmarks (-O3)
geomean vs twin: 1.0320x
inst_watch app.bench_copy +1.4% insts
ALERT: BENCH_REGRESSION app.bench_copy heap_bytes 0.0 -> 64.0 B/iter
```

Blood's JSON formats win on built-in telemetry and provenance. `BenchReport` carries `checksum`, `rss_bytes`, `peak_rss_bytes`, `buffer_copies_per_iter`, and four PMU counters with explicit `null` when unavailable. `apps/bbench` adds `predecessor`, ABBA `round` and `seq`, PMU multiplexing residency, page faults, stripped binary size, and publication tiers.

For human comparison, `benchstat` still wins cleanly. Pipe `benchfmt.blood`'s converter or `Suite` output into `benchstat` and you get aligned side-by-side baselines, spreads, percent deltas, `p`-values, and sample counts for every metric.

```bash
blood build -o benchfmt

# Convert existing blood bench JSON or --save JSONL without touching benchmark code
blood bench --json | ./benchfmt blood --pkg app --cpu 2 --hw --copies > blood.txt
./benchfmt validate --strict blood.txt
benchstat old.txt blood.txt
```

Here is real `benchstat` output verified against the exact golden format emitted by [`format.blood`](https://github.com/bwplotka/benchfmt.blood/blob/a81fe90/format.blood#L333):

```text
goos: linux
goarch: amd64
pkg: app/codec
cpu: AMD Ryzen 9
lang: blood
                    │    old.txt    │              new.txt              │
                    │    sec/op     │    sec/op     vs base             │
Decode/lang=blood-2   12.42n ± ∞ ¹    10.10n ± ∞ ¹  ~ (p=0.333 n=2) ²

                    │    old.txt    │              new.txt              │
                    │     B/op      │     B/op      vs base             │
Decode/lang=blood-2    64.00 ± ∞ ¹     32.00 ± ∞ ¹  ~ (p=0.333 n=2) ²

                    │    old.txt    │              new.txt              │
                    │   allocs/op   │  allocs/op    vs base             │
Decode/lang=blood-2    2.000 ± ∞ ¹     1.000 ± ∞ ¹  ~ (p=0.333 n=2) ²
```

### Framework comparison

| Dimension | Go `testing.B` | Rust Criterion | `benchfmt.rs` | Blood `blood bench` | `benchfmt.blood` |
| --- | --- | --- | --- | --- | --- |
| Extra dependencies | `0` | `~40+` crates | `0`, optional `pprof` | `0` | `0` |
| Loop API | `for b.Loop()` | Closure in `b.iter` | `while b.keep_running()` | `while b.step()` | `while b.step()` |
| Timer control | `ResetTimer`, `StopTimer` | `iter_batched` | `reset_timer` | Pre-loop setup only | `reset_timer` |
| Default sampling | Calibrated epochs | 100 linear-ramp samples | Calibrated epochs | 15 batches, 5 ms each | Calibrated epochs |
| Heap tracking | Process-wide | None built in | Thread-local or process | Thread-local intrinsics | Thread-local intrinsics |
| Custom metrics | `b.ReportMetric` | One `Measurement` trait | `b.report_metric` | None | `b.report_metric` |
| `/key=value` dims | Nested `b.Run` | `BenchmarkGroup` | Flat names | None | Flat names |
| `needs` and `fails` | Allowed | Allowed | Allowed | Rejected | Allowed via `Suite` |
| `pprof` output | Yes | External | Yes | Separate `blood profile` | Separate `blood profile` |
| Cross-lang tables | `benchstat` | Pairwise only | `benchstat` | Pairwise `--compare` | `benchstat` |

## What about Blood vs Go vs Rust runtime numbers?

I ran `DecodeVarints` and Prometheus Remote Write 2.0 `DecodeRemoteWrite` on the same 24-core Intel Xeon 2.20GHz Linux workstation using the [`bwplotka/benchmarks`](https://github.com/bwplotka/benchmarks/tree/ba8a43d/benchmarks/rust-go-decode) fixtures at `-benchtime 2s -count 6 -cpu 2 -benchmem`, asserting exact parity against `testdata/manifest.json` before timing. Go `1.27.4` used `golang/snappy` and `vtprotobuf`, Rust `1.99.1` used `benchfmt.rs`, `CountingAlloc`, `snap`, and `prost`, and Blood `0.0.23` used [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood/commit/a81fe90) with its first-party `snappy` and `proto` packages from [tag `v0.0.23`](https://github.com/anomalyco/blood/tree/v0.0.23). Because the host only had an LLVM trunk Clang that rejected Blood `0.0.23`'s x86-64 DataLayout, I ran `blood build --release` inside an `ubuntu:24.04` container with `BLOOD_CC=clang-18` using Ubuntu Clang `18.1.3`, then executed the native binary directly on the host.

```bash
benchstat -col /lang go.txt rust.txt blood.txt
```

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                                          │     go      │                rust                │               blood                │
                                          │   sec/op    │   sec/op     vs base               │   sec/op     vs base               │
DecodeVarints/samples=2000-2                9.103µ ± 3%   4.891µ ± 3%  -46.27% (p=0.002 n=6)   5.037µ ± 1%  -44.67% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=200-2    269.1µ ± 1%   232.6µ ± 3%  -13.55% (p=0.002 n=6)   125.5µ ± 2%  -53.36% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=2000-2   2.443m ± 1%   2.022m ± 1%  -17.23% (p=0.002 n=6)   1.282m ± 1%  -47.52% (p=0.002 n=6)
geomean                                     181.5µ        132.0µ       -27.29%                 93.23µ       -48.65%

                                          │      go      │                rust                 │                blood                 │
                                          │     B/s      │     B/s       vs base               │     B/s       vs base                │
DecodeVarints/samples=2000-2                502.7Mi ± 3%   935.6Mi ± 3%  +86.12% (p=0.002 n=6)   908.5Mi ± 1%   +80.73% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=200-2    29.44Mi ± 1%   34.06Mi ± 3%  +15.68% (p=0.002 n=6)   63.12Mi ± 2%  +114.42% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=2000-2   22.79Mi ± 1%   27.53Mi ± 1%  +20.82% (p=0.002 n=6)   43.43Mi ± 1%   +90.56% (p=0.002 n=6)
geomean                                     69.61Mi        95.73Mi       +37.53%                 135.5Mi        +94.73%

                                          │       go       │                 rust                  │                 blood                 │
                                          │      B/op      │     B/op      vs base                 │     B/op      vs base                 │
DecodeVarints/samples=2000-2                  0.000 ± 0%       0.000 ± 0%        ~ (p=1.000 n=6) ¹     0.000 ± 0%        ~ (p=1.000 n=6) ¹
DecodeRemoteWrite/proto=v2/samples=200-2    190.7Ki ± 0%     271.9Ki ± 0%  +42.59% (p=0.002 n=6)     246.1Ki ± 0%  +29.03% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=2000-2   1.568Mi ± 0%     2.053Mi ± 0%  +30.98% (p=0.002 n=6)     1.773Mi ± 0%  +13.08% (p=0.002 n=6)
geomean                                                  ²                 +23.15%               ²                 +13.42%               ²
¹ all samples are equal
² summaries must be >0 to compute geomean

                                          │       go       │                 rust                  │                blood                 │
                                          │   allocs/op    │  allocs/op    vs base                 │  allocs/op   vs base                 │
DecodeVarints/samples=2000-2                  0.000 ± 0%       0.000 ± 0%        ~ (p=1.000 n=6) ¹    0.000 ± 0%        ~ (p=1.000 n=6) ¹
DecodeRemoteWrite/proto=v2/samples=200-2     2189.0 ± 0%      1905.0 ± 0%  -12.97% (p=0.002 n=6)      861.0 ± 0%  -60.67% (p=0.002 n=6)
DecodeRemoteWrite/proto=v2/samples=2000-2   19.297k ± 0%     16.490k ± 0%  -14.55% (p=0.002 n=6)     7.526k ± 0%  -61.00% (p=0.002 n=6)
geomean                                                  ²                  -9.40%               ²                -46.47%               ²
¹ all samples are equal
² summaries must be >0 to compute geomean
```

### Why was Blood faster than Rust on Remote Write?

At first glance, that table makes Blood look faster than Rust. It is not.

On the identical, zero-allocation `DecodeVarints` loop, both compile through LLVM `-O3` and Rust is slightly ahead at `4.891µ` versus `5.037µ`, meaning Blood is `+2.99%` slower with `p=0.015`. Rebuilding Blood with `BLOOD_CPU=generic` instead of its default `x86-64-v3` stayed within `0.16%` geomean, so CPU target defaults did not skew the table. Go `1.27.4` ran `DecodeVarints` slightly slower than Go `1.26.8` in my [November post](/2026/rust-microbenchmarks-benchstat/) at `9.103µ` versus `8.536µ`, while `DecodeRemoteWrite` stayed flat.

Adding `@overflow(wrap)` to `decode_varints` did not help either. Disassembly shows LLVM already unrolled all nine continuation shifts and dropped the overflow traps in the default checked build, so `@overflow(wrap)` only shifted inlining into the benchmark closure and ran `+8.39%` slower:

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                             │   checked   │                wrap                │
                             │   sec/op    │    sec/op     vs base              │
DecodeVarints/samples=2000-2   5.037µ ± 1%   5.460µ ± 10%  +8.39% (p=0.002 n=6)
```

Instead, Blood's `~0.74 ms` lead on `DecodeRemoteWrite` at `2,000` series comes from four faster defaults in its runtime and first-party libraries:

- **Built-in thread-local slab allocator.** Rust used its default `System` allocator backed by `glibc` `malloc` and `free`. Blood's [`std/rt/slab.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/std/rt/slab.blood) and [`std/rt/buf.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/std/rt/buf.blood) put 16 KiB per-thread slabs for 32- and 64-byte blocks plus a 15-class free-list cache in front of the host allocator. Disabling that cache with `BLOOD_RT_NOCACHE=1` across `6` epochs of `500ms` slowed `DecodeRemoteWrite` by `+16.95%`:

  ```text
  goos: linux
  goarch: amd64
  pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
  cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                                          │     on      │                off                 │
                                          │   sec/op    │   sec/op     vs base               │
  DecodeRemoteWrite/proto=v2/samples=2000   1.337m ± 5%   1.564m ± 3%  +16.95% (p=0.002 n=6)
  ```

  Swapping Rust to `mimalloc` or `jemalloc` gives the same win.
- **SIMD Snappy decompression.** Blood's [`pkg/snappy/raw.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/pkg/snappy/raw.blood) uses `u8x16` and `u8x32` SIMD copies with overlap swizzle tables and decompresses `rw2_2000.snappy` in `0.094 ms/op` with `1` allocation. Pure-Rust `snap` took about `0.18 ms/op` in my November profile, and Go's assembly `golang/snappy` took about `0.12 ms/op`.
- **23-byte inline strings.** Blood's 24-byte `str` stores up to 23 bytes inline without touching the heap. In `rw2_2000.snappy`, `2,165` of `2,869` symbols fit inline, so decoding and UTF-8-validating every symbol took only `715` allocations and `0.101 ms/op`. Rust's `prost` allocates a heap `String` for every non-empty symbol.
- **Pre-reserved SIMD packed varints.** Blood's [`pkg/proto/reader/packed_varint.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/pkg/proto/reader/packed_varint.blood) counts varints, calls `out.reserve(count)`, and decodes with 16-byte SIMD MaskedVByte. In my November profile, `prost` pushed packed `labels_refs` one `u32` at a time, spending `18.7%` of CPU in `RawVecInner::grow_amortized`. Combined with inline `str`, Blood cuts allocations from `16.490k` to `7.526k allocs/op`, with `1.773Mi B/op` sitting between Go's `1.568Mi` and Rust's `2.053Mi`. Running `1000x` under `/usr/bin/time -v` confirmed `1.33s` total CPU and `3,500 KiB` peak RSS.

### Bonus: hand-decoding Remote Write 2.0 in Rust vs Blood

To verify that library defaults explain the gap, I removed `snap`, `pkg/snappy`, `prost`, and `pkg/proto` and wrote the exact same scalar Protobuf wire decoder by hand in both languages. The scratch harnesses came out to `517` lines of Rust, including both string modes below, and `440` lines of Blood, with no dependencies beyond `benchfmt`. Both read the pre-decompressed `rw2_200.pb` and `rw2_2000.pb` fixtures, run the same `count_varints` plus `reserve` loop for packed fields, validate UTF-8, and assert the same `manifest.json` counts and `f64` XOR before timing at `-benchtime 2s -count 6 -cpu 2 -benchmem`.

First, here is the identical owned-string contract comparing Rust on `glibc`, default Blood, and Blood with `BLOOD_RT_NOCACHE=1`:

```bash
benchstat -col /lang -filter '-.unit:B/s' hand_rust.txt hand_blood.txt hand_blood_nocache.txt
```

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                                     │     rust     │               blood               │           blood-nocache            │
                                     │    sec/op    │   sec/op     vs base              │   sec/op     vs base               │
DecodeRemoteWriteHand/samples=200-2    156.7µ ± 38%   166.4µ ± 2%       ~ (p=0.065 n=6)   201.4µ ± 1%        ~ (p=0.065 n=6)
DecodeRemoteWriteHand/samples=2000-2   1.625m ±  5%   1.662m ± 7%       ~ (p=0.132 n=6)   1.911m ± 5%  +17.60% (p=0.002 n=6)
geomean                                504.6µ         526.0µ       +4.22%                 620.3µ       +22.93%

                                     │     rust     │               blood                │           blood-nocache            │
                                     │     B/op     │     B/op      vs base              │     B/op      vs base              │
DecodeRemoteWriteHand/samples=200-2    195.6Ki ± 0%   210.4Ki ± 0%  +7.56% (p=0.002 n=6)   210.4Ki ± 0%  +7.56% (p=0.002 n=6)
DecodeRemoteWriteHand/samples=2000-2   1.418Mi ± 0%   1.534Mi ± 0%  +8.19% (p=0.002 n=6)   1.534Mi ± 0%  +8.19% (p=0.002 n=6)
geomean                                532.9Ki        574.8Ki       +7.88%                 574.8Ki       +7.88%

                                     │    rust     │               blood                │           blood-nocache            │
                                     │  allocs/op  │  allocs/op   vs base               │  allocs/op   vs base               │
DecodeRemoteWriteHand/samples=200-2    1224.0 ± 0%    860.0 ± 0%  -29.74% (p=0.002 n=6)    860.0 ± 0%  -29.74% (p=0.002 n=6)
DecodeRemoteWriteHand/samples=2000-2   9.689k ± 0%   7.525k ± 0%  -22.33% (p=0.002 n=6)   7.525k ± 0%  -22.33% (p=0.002 n=6)
geomean                                3.444k        2.544k       -26.13%                 2.544k       -26.13%
```

Once the libraries match, Blood's lead disappears. Even with its slab cache and 23-byte inline `str` cutting allocations by `22.33%` at `2,000` series, Blood at `1.662m` is statistically tied with Rust at `1.625m` with `p=0.132`. Disabling Blood's slab cache puts both on host `glibc` and drops Blood to `1.911m`, `+17.60%` slower than Rust with `p=0.002`.

One `samples=200` Rust epoch hit a transient host spike, leaving a `± 38%` spread, so `samples=2000` is the cleaner signal. Comparing back to the library run confirms both halves of the story: replacing `prost` dropped Rust from `2.022m` and `16.490k allocs/op` to `1.625m` and `9.689k allocs/op`, while dropping `pkg/proto`'s SIMD MaskedVByte slowed Blood from roughly `1.19m` without Snappy to `1.662m`.

Second, Rust's lifetimes let the same decoder borrow `symbols` straight from the input buffer as `Vec<&'a str>` after `std::str::from_utf8` with zero string allocations, cutting `2,000` series to `1.176m`, `29.27%` faster than Blood's default hand decoder:

```bash
benchstat -col /lang -filter '-.unit:B/s' hand_blood.txt hand_rust_borrowed.txt
```

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                                     │    blood    │           rust-borrowed            │
                                     │   sec/op    │   sec/op     vs base               │
DecodeRemoteWriteHand/samples=200-2    166.4µ ± 2%   127.6µ ± 7%  -23.32% (p=0.002 n=6)
DecodeRemoteWriteHand/samples=2000-2   1.662m ± 7%   1.176m ± 4%  -29.27% (p=0.002 n=6)
geomean                                526.0µ        387.3µ       -26.36%

                                     │    blood     │            rust-borrowed            │
                                     │     B/op     │     B/op      vs base               │
DecodeRemoteWriteHand/samples=200-2    210.4Ki ± 0%   161.9Ki ± 0%  -23.07% (p=0.002 n=6)
DecodeRemoteWriteHand/samples=2000-2   1.534Mi ± 0%   1.288Mi ± 0%  -16.00% (p=0.002 n=6)
geomean                                574.8Ki        462.1Ki       -19.61%

                                     │    blood    │           rust-borrowed            │
                                     │  allocs/op  │  allocs/op   vs base               │
DecodeRemoteWriteHand/samples=200-2     860.0 ± 0%    696.0 ± 0%  -19.07% (p=0.002 n=6)
DecodeRemoteWriteHand/samples=2000-2   7.525k ± 0%   6.821k ± 0%   -9.36% (p=0.002 n=6)
geomean                                2.544k        2.179k       -14.35%
```

Blood cannot write that zero-copy `Vec<view str>` variant yet because it has no way to validate UTF-8 bytes into a `view str` without copying, tracked in [issue #464](https://github.com/anomalyco/blood/issues/464). The takeaway is simple: Blood's standard runtime and first-party packages ship impressively fast defaults, while Rust gives you slightly tighter raw codegen plus lifetime-backed zero-copy when you need to push further.

## First impressions from writing a real Blood package

`benchfmt.blood` ended up at 1,858 lines of Blood across four source files plus 367 lines of tests, passing `blood check`, `blood lint` with zero findings, and the Linux CI job in [run 51940292344](https://github.com/bwplotka/benchfmt.blood/actions/runs/51940292344) on `ubuntu-latest` with Clang 18 and all 19 native tests passing.

Three things genuinely impressed me:

- **Testing with `provide` is a joy.** Testing [`run_cli`](https://github.com/bwplotka/benchfmt.blood/blob/a81fe90/convert_tests.blood#L87-L104) took zero mock traits and zero temp directories. Wrapping the test in `provide { std.sys.MemFs, std.sys.Stdio.Capture }` gave me an isolated filesystem and captured stdin and stdout in one line.
- **Diagnostics and `blood lint` punch above their weight.** `blood check` caught borrow escapes and missing `?` with specific fix hints. `blood lint` immediately flagged `silent_catch` wildcard arms, `clone_in_loop`, `needless_clone`, `bool_param_flag`, and an unused `fails` entry.
- **Honest verification boundaries.** Blood's `compiler/prove` verifier discharges provable bounds and overflow checks deterministically without an SMT solver, and `pkg/verify` exposes a `Proof<A>` enum that distinguishes `.Proved` exhaustive finite-state traversal from `.Bounded` and `.Sampled` runs. Separating proved and sampled verdicts in the type itself is refreshing.

Four rough edges stood out just as clearly:

- **VM testing skips host effects.** `blood test --engine vm` ran 15 of my 19 tests without Clang, yet refused the 4 tests touching `std.perf.now_ns()`, `std.sys.Stdio.Capture`, or `std.sys.MemFs`. Even `std.os.host_cpu()` calls `uname` and forces native execution, which is why `benchfmt.blood` exposes pure `convert_blood_json_with` and `new_suite_with` helpers.
- **Build speed only shines on `check`.** Warm type-checking is snappy, and Blood's own [`blood-benchmarks`](https://github.com/anomalyco/blood-benchmarks) repository reports `80.53 ms` versus `7,568 ms` for batch `cargo check --workspace` on a 1.045-million-line chain. The same benchmark repo honestly lists a leaf body-edit dev build at `9,480 ms` versus `742.9 ms` for `cargo build --offline`, plus a slower cold release build at `62,462 ms` versus `41,805 ms`.
- **Workspace-only local dependencies.** A `.Path` dependency in `package.blood` must live under a shared `workspace.blood` ancestor, so quick cross-folder experiments need a workspace file or a `.Git` dependency.
- **Pre-alpha stability.** Blood's `0.0.x` releases move daily with no backward compatibility, the ownership checker has documented gaps, and `blood bench` itself has open bugs like spurious checksum mismatches in [issue #1916](https://github.com/anomalyco/blood/issues/1916).

## Summary

Should you use Blood in production today? No, and Blood's own authors say the same thing. Should you keep an eye on Blood? Yes. Static `needs` and `provide` effects, built-in `std.perf` allocation counters, capability-gated dependencies, and a strict `Proof<A>` verification vocabulary solve real pain points in Go and Rust.

For benchmarking specifically, keeping [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood) around gives me Go proposal 14313 validation, a `Suite` runner that matches Go and `benchfmt.rs`, and a converter from `blood bench` and `bbench` JSON straight into `benchstat`. In parallel, the best long-term home for preserving per-batch allocation arrays, showing allocation columns in `bench_render_table`, and adding `report_metric` or `--format benchfmt` is upstream in `anomalyco/blood`.

Try [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood) out, and let me know on GitHub what breaks on your machine or which Blood features you want compared next.
