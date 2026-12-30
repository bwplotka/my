---
title: "Blood vs Go and Rust: Code, Speed, and First Impressions"
date: "2026-12-29"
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

> **TL;DR:** I took [Blood](https://github.com/anomalyco/blood), a new GC-free systems language without Rust-style lifetime annotations, for a spin against Go and Rust. I compare `DecodeVarints` and protobuf decoding side by side, plus first impressions from writing [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood) for `benchstat`.
>
> Generally, Blood is not ready for production, yet it packs sharp ideas like typed `fails`, `provide` effects, and built-in allocation counters. It often beats default Rust,  not because or some magic Blood compiler or feature, but because Blood is simply newer and carries no legacy standard library or API compatibility debt yet. 
>
> **That matches [Ray Myers' take on Blood vs `ripgrep`](https://www.linkedin.com/feed/update/urn:li:activity:7543713835312959489/): you can match those wins in Rust, which raises the bigger question of whether we still need such strong compatibility guarantees in the AI era**.

It's fun to learn new languages, including coding ones. With LLMs it's easier than ever to learn and **[create them](https://x.com/deedydas/status/2133975876870234409)** so we should expect new stuff more often. Yes, it might be scary to see most of the SW being rewritten (often without a good reason 🙃), but I think there's a lot of value. While unstable, distracting, and not ideal for production use, rewritten SW often packs amazing ideas and innovations we can combine one day into better tech in the future.

That's why I got curious about a new systems language called [Blood](https://blood-lang.org), which started flooding my feeds. [Anomaly](https://anoma.ly), the team behind [OpenCode](https://opencode.ai), published the first public pre-alpha release `v0.0.19` on December 22, 2026, led by Kit Langton. A week later, the repo already sits past 21,300 stars, nearly 3,400 open issues, and around 270 open pull requests. Things move quickly.

Blood compiles to native code through LLVM and Clang, and it can also target WebAssembly. The language promises compile-time memory safety with no GC and no explicit [Rust-style lifetime annotations](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html) like `'a`. It includes typed effects, capability-gated packages, property testing, model checking, and fast incremental checks across a claimed 3.6-million-line monorepo. Their launch also leaned into slick marketing, starting with the promo video from Kit Langton's [announcement post on X](https://x.com/kitlangton/status/2135472599459320165):

{{< raw >}}
<video controls preload="metadata" playsinline style="width:100%;max-width:100%;border-radius:8px;" src="https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681">
  Watch the Blood launch video on <a href="https://x.com/kitlangton/status/2135472599459320165">X</a>.
</video>
{{< /raw >}}

Just like I did for [Rust](/2026/rust-microbenchmarks-benchstat/), I wanted to compare Go, Rust, and Blood code and performance side by side, reusing Go's [`benchstat`](/2024/go-microbenchmarks-benchstat/) workflow for the numbers! 💪

## Comparing code: Go vs Rust vs Blood

Let's look at some code!

I reused `DecodeVarints` from my [`benchfmt.rs` post](/2026/rust-microbenchmarks-benchstat/), a zero-allocation unsigned LEB128 varint stream decoder.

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

Let's now look at the same decoder in Blood `0.0.23`, checked with `blood check` and run under `blood test --engine vm`.

I added short comments on some interesting new parts of the language.

```rust
// Generates Eq, Show (formatting), and Copy impls, like Rust's #[derive].
@derive(std.Eq, std.Show, Copy)
pub enum VarintError {
    DstTooSmall,
    UnexpectedEof,
    Overflow,
}

// [u8] is a byte slice, borrowed read-only by default (like Rust's &[u8]).
// mut borrows dst exclusively; fails lists checked errors instead of Rust's Result or Go's errors.
pub fn decode_varints(src: [u8], mut dst: Vec<u64>) -> u64 fails { VarintError } {
    // Locals are mutable by default (no let mut), and semicolons are omitted.
    let n: u64 = 0
    let i: u64 = 0
    let src_len = src.len()
    // Condition loop, like Rust's while and Go's `for cond`.
    while i < src_len {
        if n >= dst.len() {
            // Leading dot infers VarintError from the fails clause.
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
        // Infinite loop until break, like Rust's loop and Go's bare `for`.
        // (why have two things doing the same job instead of a bare 'while'?)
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
    // Implicit return of the final expression, no `return` keyword (like Rust, unlike Go).
    n
}
```

Honestly, except for that `loop` vs `while` duplication, implicit returns, and that eye-bleeding snake case for functions (I spent too much time with Go), Blood reads quite well! It sort of reads like a calmer middle ground between Go and Rust:

- **No `let mut` or semicolons.** Locals are mutable by default, while parameter modes stay explicit at signatures and call sites: `src: [u8]` borrows for read, `mut dst: Vec<u64>` borrows exclusively, and `move` transfers ownership. I like call-site `mut` and `move` because mutation jumps out in review. I also don't mind mutable-by-default locals - we don't have that choice in Go anyway (:
- **Typed `fails` clauses.** Functions declare exact errors like `fails { VarintError }` and exit with `fail .DstTooSmall`. Unlike Go's `error`, the compiler requires `?` propagation or exhaustive `try { ... } catch { ... }`, rejecting missing branches with `unhandled_failure` and dead arms with `unreachable_catch_arm`. It's an interesting way to cut `if err != nil` noise and Rust wrapper enums, though large APIs must avoid checked-exception sprawl.
- **No `&` or `'a` lifetimes.** The compiler tracks borrow origins instead, with four trade-offs:
  - `Vec.get`, `Map.get`, and `Map.keys` clone by default; zero-copy reads need `get_view`, `keys_view()`, or `view_of()`.
  - Capturing closures are second-class, so you cannot store them in structs or `Vec`. There is no `Vec.iter()` or `Map.iter()` yet, only `for` and `for_each`.
  - `let r = rows[i]` holds an active view that blocks writing to `rows` until `r`'s last use. Multi-input return views can need a `from { a, b }` hint.
  - Non-copy elements cannot move out of `v[i]` without `Vec.take` or `Vec.replace`, and there is no hidden refcounting without `linear` `Shared<T>`.
- **Explicit conversions and checked release math.** Blood replaces Rust's `as` with `.to_u64()`, though integer `.to_*()` calls still wrap silently. For arithmetic, Rust checks integer overflow in debug mode and silently wraps in `--release`, while Go always wraps. Blood keeps overflow and shift-count checks enabled even in `--release` builds and traps on overflow, unless you opt out with `@overflow(wrap)` or `.wrapping_add`. Keeping those checks on in release builds is a great safety default, and LLVM removed them in `DecodeVarints` anyway.

## Runtime performance: Go vs Rust vs Blood

OK, readability aside, let's look at performance. After all, the marketing was strong, so can Blood beat Rust?

I ran `DecodeVarints` and Prometheus Remote Write 2.0 `DecodeRemoteWrite` on a 24-core Intel Xeon 2.20GHz Linux host using [`bwplotka/benchmarks`](https://github.com/bwplotka/benchmarks/tree/ba8a43d/benchmarks/rust-go-decode) at `-benchtime 2s -count 6 -cpu 2 -benchmem`, verifying `testdata/manifest.json` parity first. Go `1.27.4` used `golang/snappy` and `vtprotobuf`; Rust `1.99.1` used `benchfmt.rs`, `snap`, and `prost`; Blood `0.0.23` used [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood/commit/a81fe90) and first-party `snappy` and `proto` from [`v0.0.23`](https://github.com/anomalyco/blood/tree/v0.0.23). Blood compiled in `ubuntu:24.04` with Clang `18.1.3` because the host's LLVM trunk rejected its x86-64 DataLayout, then ran natively.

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

### Why did Blood beat Rust on protobuf decoding?

Out of the box, Blood really **is** faster here: `1.282m` vs Rust's `2.022m` on `DecodeRemoteWrite` at `2,000` series (`36.60%` faster, with less than half the allocations). But the real gem comes when we dig into **why**, and it proves **that the only superpower of Blood is that... it's newer (:**.

> Essentially, there's nothing special in Blood's compiler that generates more efficient machine code than Rust's. Blood simply does not have tech debt in its standard libraries (yet).
> 
> It's an interesting observation. Simply "rewriting" software often exposes problems that can be "simply" solved in older software IF we are willing to break compatibility. That brings us to the question: **with AI, do we need such strong compatibility guarantees?**

Let's prove the above. On the identical `DecodeVarints` loop (no Protobuf or Snappy libraries involved), both languages compile through LLVM `-O3` and Rust is slightly ahead at `4.891µ` vs `5.037µ`, putting Blood `+2.99%` behind with `p=0.015`. Rebuilding Blood with `BLOOD_CPU=generic` instead of its default `x86-64-v3` stayed within `0.16%` geomean, so CPU target flags did not skew the table.

I also checked whether Blood's `+2.99%` gap on `DecodeVarints` came from the release-mode overflow checks mentioned earlier. Adding Blood's `@overflow(wrap)` attribute disables those runtime checks on `decode_varints` so it wraps like Rust in `--release`. Surprisingly, disabling the checks ran `+8.39%` slower: LLVM had already removed the overflow traps in the default checked build, so `@overflow(wrap)` only shifted inlining into the benchmark closure. Below are Blood-only numbers comparing default Blood (`checked`) against Blood with `@overflow(wrap)` (`wrap`):

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                             │   checked   │                wrap                │
                             │   sec/op    │    sec/op     vs base              │
DecodeVarints/samples=2000-2   5.037µ ± 1%   5.460µ ± 10%  +8.39% (p=0.002 n=6)
```

So on `DecodeRemoteWrite`, Blood's `~0.74 ms` lead at `2,000` series comes from four faster runtime and library defaults you can match by tuning Rust, not faster compiler codegen:

- **Per-thread slab allocator.** Rust used `glibc` `malloc`. Blood's [`slab.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/std/rt/slab.blood) and [`buf.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/std/rt/buf.blood) front `malloc` with 16 KiB slabs and a 15-class free list. `BLOOD_RT_NOCACHE=1` across `6` epochs of `500ms` slowed Blood `+16.95%`; `mimalloc` or `jemalloc` gives Rust the same win:

  ```text
  goos: linux
  goarch: amd64
  pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
  cpu: Intel(R) Xeon(R) CPU @ 2.20GHz
                                          │     on      │                off                 │
                                          │   sec/op    │   sec/op     vs base               │
  DecodeRemoteWrite/proto=v2/samples=2000   1.337m ± 5%   1.564m ± 3%  +16.95% (p=0.002 n=6)
  ```

- **SIMD Snappy.** [`raw.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/pkg/snappy/raw.blood) uses `u8x16` and `u8x32` copies: `0.094 ms/op` and `1` alloc on `rw2_2000.snappy`, vs `~0.18 ms/op` for Rust `snap` and `~0.12 ms/op` for Go `golang/snappy` in my [November post](/2026/rust-microbenchmarks-benchstat/).
- **23-byte inline strings.** Blood's 24-byte `str` inlines up to 23 bytes. In `rw2_2000.snappy`, `2,165` of `2,869` symbols fit inline: `715` allocs and `0.101 ms/op`, while `prost` allocates a heap `String` per non-empty symbol.
- **Pre-reserved SIMD packed varints.** [`packed_varint.blood`](https://github.com/anomalyco/blood/blob/v0.0.23/pkg/proto/reader/packed_varint.blood) counts, calls `reserve`, and decodes with 16-byte MaskedVByte. `prost` pushed `labels_refs` one `u32` at a time, spending `18.7%` of CPU in `RawVecInner::grow_amortized`. Total allocs drop from `16.490k` to `7.526k allocs/op`.

### Experiment: hand-decoded Remote Write 2.0

On the Rust side, `prost` is known to have a [memory issue that it cannot remove due to API compatibility](https://github.com/tokio-rs/prost/issues/1469#issuecomment-7986710895): keeping public `Vec<T>` and `String` fields drops inner allocations on `clear()` instead of reusing them.

As a result, it's common knowledge (e.g. we do this in the `prometheus.rs` project) to AI-type decoding code rather than generate it (😱). Let's drop Snappy, `prost`, and Blood's `pkg/proto`, and write the same scalar Protobuf decoder by hand: `517` lines of Rust for both string modes below, and `440` lines of Blood. Both read pre-decompressed `rw2_200.pb` and `rw2_2000.pb`, count and reserve packed fields, validate UTF-8, and assert `manifest.json` parity at `-benchtime 2s -count 6 -cpu 2 -benchmem`.

Owned strings, Rust on `glibc` vs default Blood vs `BLOOD_RT_NOCACHE=1`:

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

The lead disappears. At `2,000` series, default Blood at `1.662m` ties Rust at `1.625m` with `p=0.132`, despite cutting allocations by `22.33%`. With the slab cache off, both hit `glibc` and Blood runs `1.911m`, `+17.60%` slower with `p=0.002`. Ignore the `± 38%` spread on `samples=200`; one Rust epoch hit a host spike.

Now, we can do better! With Rust lifetimes (missing in Blood, claimed as an advantage), borrowing `symbols` straight from the input buffer as `Vec<&'a str>` cuts `2,000` series to `1.176m`, `29.27%` faster than default Blood:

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

You cannot write `Vec<view str>` yet because validating UTF-8 into a `view str` without copying is still open in [issue #464](https://github.com/anomalyco/blood/issues/464).

## How I benchmarked Blood with `benchstat`

Blood already ships `blood bench`, `std.perf`, and `hyperfine`-style `apps/bbench`. The runner discovers `bench_*` functions with a `while b.step()` loop like Go's `for b.Loop()`, and `std.perf` exposes per-thread `heap_allocs()`, `heap_bytes()`, and `buffer_copies()` without a custom `#[global_allocator]`.

For cross-language `benchstat`, `blood bench` still fell short. It rejects host `needs` like disk I/O since [PR #1788](https://github.com/anomalyco/blood/pull/1788), Blood lacks `include_bytes!` in [issue #1547](https://github.com/anomalyco/blood/issues/1547), and `blood bench` silently skips `fails` functions and emits custom formats instead of [`benchfmt`](https://go.googlesource.com/proposal/+/master/design/14313-benchmark-format.md).

So I wrote [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood), a zero-dependency converter and `Suite` runner matching [`benchfmt.rs`](https://github.com/bwplotka/benchfmt.rs). Running from `main()` also shows Blood's `provide` blocks and `?` propagation out of a trailing closure:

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

Because capturing closures cannot live in a `Vec`, `suite.bench` runs right away instead of queueing for `.run()`. See the [`benchfmt.blood` repo](https://github.com/bwplotka/benchfmt.blood) for the manual loop API and `blood bench --json` converter.

### Does `benchfmt.blood` match `blood bench`?

`benchfmt.blood` reads the same `std.perf` clock and allocation counters as `blood bench`, and both the JSON converter and `Suite` pass `benchfmt validate --strict`.

To check overhead, I inlined the varint fixture so `blood bench` could run without disk access and compared `blood bench --json` against `Suite` on `DecodeVarints`:

```bash
benchstat -ignore cpu -filter '-.unit:B/s' blood-bench.txt benchfmt-suite.txt
```

```text
goos: linux
goarch: amd64
pkg: github.com/bwplotka/benchmarks/benchmarks/rust-go-decode
                           │ blood-bench.txt │         benchfmt-suite.txt         │
                           │     sec/op      │   sec/op     vs base               │
DecodeVarints/samples=2000       6.352µ ± 6%   5.251µ ± 6%  -17.33% (p=0.002 n=6)

                           │ blood-bench.txt │      benchfmt-suite.txt       │
                           │      B/op       │    B/op     vs base           │
DecodeVarints/samples=2000        0.000 ± 0%   0.000 ± 0%  ~ (p=1.000 n=6) ¹
¹ all samples are equal

                           │ blood-bench.txt │      benchfmt-suite.txt       │
                           │    allocs/op    │ allocs/op   vs base           │
DecodeVarints/samples=2000        0.000 ± 0%   0.000 ± 0%  ~ (p=1.000 n=6) ¹
¹ all samples are equal
```

Both report zero allocations, and the converter matches `blood bench`'s raw median. The timing gap comes from LLVM codegen, not harness overhead. Calling the same `bench_decode_varints` and `std.perf.Bencher` from a `blood build --release` binary matches `Suite` and a plain `for` loop at around `5µ`, because `decode_varints` stays an out-of-line function and LLVM unrolls its inner continuation-byte loop into immediate shifts. Inside `blood bench`'s generated driver, LLVM inlines `decode_varints` into `__bb_run_case` and leaves that inner loop rolled with a variable `shlx` shift per byte. Timing `DecodeRemoteWrite` under `/usr/bin/time -v` also stayed within `4%` of `Suite`.

## First impressions

After writing [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood) (1,858 lines plus 367 lines of tests, passing `blood check`, `blood lint`, and all 19 native tests in [CI](https://github.com/bwplotka/benchfmt.blood/actions/runs/51940292344) on Clang 18) and the decoders above, here is what stood out about both the language and its tooling.

There are many things I liked:

- **Typed `fails` and explicit call-site modes.** Exhaustive `fails` clauses cut Go's `if err != nil` noise and Rust wrapper enums, while call-site `mut` and `move` make mutations easy to spot in review.
- **Stronger runtime defaults.** Overflow checks stay on in `--release`, `str` inlines up to 23 bytes, and the runtime ships a per-thread slab allocator out of the box.
- **Testing with `provide`.** Wrapping [`run_cli`](https://github.com/bwplotka/benchfmt.blood/blob/a81fe90/convert_tests.blood#L87-L104) in `provide { std.sys.MemFs, std.sys.Stdio.Capture }` isolated the filesystem and stdio in one line, no mock traits or temp dirs.
- **Diagnostics and `blood lint`.** Clear borrow-escape hints, and `blood lint` caught `silent_catch`, `clone_in_loop`, `needless_clone`, and unused `fails` right away.
- **Honest verification types.** `compiler/prove` checks bounds and overflow without an SMT solver, and `Proof<A>` separates `.Proved` from `.Bounded` and `.Sampled`.
- **Readability.** Blood reads pretty well, better than Rust. Skipping `let mut`, semicolons, and `'a` lifetime noise makes code much easier to scan.

Rough edges:

- **Trade-offs from dropping lifetimes.** Capturing closures cannot live in structs or `Vec`, `Vec.iter()` and `Map.iter()` are missing, lookups like `Vec.get` and `Map.get` clone unless you call `*_view`, and there is no zero-copy `Vec<view str>` yet ([issue #464](https://github.com/anomalyco/blood/issues/464)).
- **Syntax quirks and error sprawl.** Having both `loop` and `while`, implicit returns, and `snake_case` functions felt awkward coming from Go. Integer `.to_*()` casts still wrap silently, and `fails` clauses risk checked-exception sprawl in larger APIs.
- **VM skips host effects.** `blood test --engine vm` ran 15 of 19 tests without Clang, skipping the 4 touching `now_ns()`, `MemFs`, or `Stdio.Capture`.
- **Fast `check`, slower builds.** [`blood-benchmarks`](https://github.com/anomalyco/blood-benchmarks) reports `80.53 ms` warm `check` vs `7,568 ms` for `cargo check --workspace` on 1.045M lines. Leaf dev rebuilds run slower at `9,480 ms` vs `742.9 ms`, and cold release takes `62,462 ms` vs `41,805 ms`.
- **Workspace-only `.Path` deps.** Local path dependencies require a shared `workspace.blood` ancestor.
- **Pre-alpha churn.** Daily breaking `0.0.x` releases, documented ownership-checker gaps, and bugs like spurious checksum mismatches in [issue #1916](https://github.com/anomalyco/blood/issues/1916).

## Summary

Use Blood in production? No, and its authors agree. Watch it? Yes. It also scores well on readability, sitting cleanly between Go and Rust once you get past `loop` and `snake_case`. Typed `fails`, `provide` effects, 23-byte inline strings, built-in `std.perf` counters, and `Proof<A>` are sharp ideas.

The main takeaway on speed is simple: Blood's compiler does not beat Rust's codegen. Blood just starts fresh without standard library or API compatibility debt yet. With matching code, Blood tracks Rust, while Rust pulls ahead once you reach for zero-copy lifetimes. Rewrites mostly expose what older software could already do if we were willing to break compatibility, leaving an open question: with AI, do we still need such strong compatibility guarantees?

Try [`benchfmt.blood`](https://github.com/bwplotka/benchfmt.blood), and let me know on GitHub what to compare next.
