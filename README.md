# burnrate

[![ci](https://github.com/Blessed4rea1/burnrate/actions/workflows/ci.yml/badge.svg)](https://github.com/Blessed4rea1/burnrate/actions/workflows/ci.yml)

A command-line gate that stops a bad release. It reads an access log, works out how fast the service is burning its error budget, and exits non-zero when the objective is breached.

```console
$ ./burnrate examples/bad-release.log
BREACH  availability 99.3333%  target 99.9000%

 requests  errors  burn rate    p50    p95    p99  route
      600       4      6.67x     42    200    312  (all)
       37       3     81.09x    202    421    432  /checkout
      157       1      6.37x     88    238    315  /search
      254       0      0.00x     41     90    146  /users/:id
      152       0      0.00x      2      7      9  /health
$ echo $?
1
```

The worst route comes first, so the table also says where to look.

It is written in [Blood](https://github.com/anomalyco/blood), a new compiled language, and uses only its standard library.

## What is a burn rate?

A 99.9% target allows 1 failed request in 1,000. That allowance is the error budget. A burn rate of 1x spends it exactly as fast as the target allows, and 6.67x spends it 6.67 times too fast.

    burn rate = (errors / requests) / (1 - target)

Only 5xx responses count as errors. The rate covers whatever the log covers, so pass in the window you want to judge.

## Use it in a pipeline

```sh
# After sending traffic to a canary:
./burnrate --slo 99.9 --max-burn 2 --p95-ms 300 --min-requests 500 canary.log
```

| Exit code | Meaning |
|---|---|
| 0 | Objective met |
| 1 | Burn rate or p95 latency over the limit |
| 2 | Bad input, or not enough data for a verdict |

| Option | Default | |
|---|---|---|
| `--slo` | `99.9` | Availability target in percent |
| `--max-burn` | `1.0` | Highest burn rate that passes |
| `--p95-ms` | `0` | Highest p95 latency that passes (0 = off) |
| `--min-requests` | `1` | Fewest requests needed for a verdict |
| `--top` | `10` | Routes to list in the table |
| `--json` | | Print JSON with every route |

Use `-` as the file to read stdin.

## Log formats

- **JSON lines:** `{"path":"/checkout","status":503,"ms":41}`, where `ms` is optional.
- **nginx or Apache combined.** For latency, add `$request_time` to the end of the nginx format.

One file can mix both. Unreadable lines are skipped and counted in the output.

## Build

Needs Blood 0.0.28 and Clang 16 or newer.

```sh
blood test
blood build -o burnrate
```

## Design notes

- **No data is not a pass.** An empty log exits 2, so a broken log path can't approve a release.
- **Integer arithmetic.** Targets are parts per million and burn rates round up, so rounding can't turn a breach into a pass. A property test checks this against the exact inequality.
- **Logs are untrusted input.** Routes go into a map keyed against hash flooding, and terminal escape codes are replaced before printing.
- **Tests never touch the machine.** `main` runs end to end against an in-memory file system and a captured terminal.

| File | Job |
|---|---|
| `parse.blood` | Log line to request |
| `stats.blood` | Grouping, percentiles, budget arithmetic |
| `gate.blood` | Pass, breach or no data |
| `report.blood` | Table and JSON output |
| `main.blood` | Command line |

## Limits

- The whole log is held in memory: about 214 MB for a 71 MB log of 1 million lines, which took 0.6 s on a 2-core Linux VM.
- Only numeric path segments are grouped. UUIDs and slugs each count as their own route.
- Blood is pre-alpha, so the compiler version is pinned and an upgrade may need code changes.

## License

MIT
