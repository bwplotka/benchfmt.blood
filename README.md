# benchfmt.blood

Go [Benchmark Data Format](https://go.googlesource.com/proposal/+/master/design/14313-benchmark-format.md) (`benchfmt`) writer, validator, microbenchmark runner, and JSON converter written in pure [Blood](https://github.com/anomalyco/blood). Built as a companion to [benchfmt.rs](https://github.com/bwplotka/benchfmt.rs) so Go, Rust, and Blood benchmarks can be compared side by side with [`benchstat`](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat).

## What it provides

- `format.blood`: strict Go proposal 14313 `Header` and `Record` formatting, name sanitization preserving `/key=value` dimensions, Go `testing/benchmark.go` 4-significant-digit widths, and `validate_text` format verification. Zero `needs`, zero `unsafe`.
- `runner.blood`: closure-free `Bencher` cursor (`while b.step()`) and `Suite` built directly on `std.perf.now_ns()`, `heap_allocs()`, `heap_bytes()`, and `buffer_copies()`. Supports Go-compatible `-bench`, `-benchtime`, `-count`, `-cpu`, and `-benchmem` flags, `set_bytes`, `report_allocs`, `report_copies`, `report_metric`, and `reset_timer`.
- `convert.blood`: converters from `std.perf.BenchReport`, `blood bench --json`, `blood bench --save` JSONL snapshots, verdict JSON, and `apps/bbench` `bbench.v1` reports into `benchfmt` lines (one line per recorded batch or sample). Includes pure `*_with` variants that accept an explicit `Header` without host syscalls.
- `main.blood`: `benchfmt` CLI with `blood`, `bbench`, and `validate` subcommands.

## Usage

### Convert existing Blood benchmark output

```sh
blood build -o benchfmt

# Convert `blood bench --json` and compare with benchstat
blood bench --json > raw.json
./benchfmt blood --pkg my/pkg --cpu 2 --hw --copies raw.json > blood.txt
./benchfmt validate --strict blood.txt
benchstat old.txt blood.txt

# Convert `blood bench --save` JSONL or `bbench` v1 JSON
./benchfmt blood baseline.jsonl > base.txt
./benchfmt bbench --hw --rss bbench.json > cli.txt
```

### Run benchmarks with `Suite`

Add `benchfmt` to `package.blood` via a Git source and drive `Suite` from your benchmark entry point:

```blood
namespace mybench

pub fn main() fails { benchfmt.FormatError, std.sys.IoError } {
    provide { std.sys.Host } {
        let suite = benchfmt.suite_from_env("my/pkg")?
        suite.with_header("lang", "blood")
        let data = "hello world"

        suite.bench("Hash/size=11") { mut b =>
            b.set_bytes(data.len())
            b.report_allocs()
            let acc: u64 = 0
            while b.step() {
                acc = acc.wrapping_add(data.len())
            }
            let _ = acc.black_box()
            b.report_metric(data.len().to_f64(), "wire-B/op")?
        }?
    }
}
```

Run with Go-style flags:

```sh
./mybench -bench '^BenchmarkHash' -benchtime 2s -count 6 -cpu 2 -benchmem | tee blood.txt
benchstat -col /size old.txt blood.txt
```

For benchmarks that require `needs` effects (such as `std.sys.MemFs`), drive epochs directly without a closure:

```blood
let count = suite.epochs("Read/memfs")?
for _ in 0..count {
    let b = suite.start("Read/memfs")
    while b.step() {
        let _ = std.sys.Fs.read_text("sample.txt")?
    }
    suite.emit(b.finish())?
}
```

## Notes and caveats

- Blood `0.0.23` is pre-alpha with no backward compatibility before 1.0.
- `std.perf.heap_allocs()` and `heap_bytes()` are thread-local counters. Multi-threaded benchmarks that allocate on worker threads do not include off-thread allocations in `B/op` or `allocs/op`.
- `std.perf.Bencher.finish()` collapses per-batch allocations, heap bytes, buffer copies, and PMU counters into single averages, so `benchfmt blood` repeats those report-level averages alongside each exact per-batch `ns/op`. Using `Suite` records per-epoch `B/op`, `allocs/op`, and `buffer-copies/op` directly.
- `benchfmt.blood` does not emit `pprof` profiles; use `blood profile` for CPU and heap profiling.

## License

Apache-2.0
