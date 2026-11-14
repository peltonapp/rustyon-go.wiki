# Performance

This page shows how fast rustyon is, how it compares to Go's `encoding/json`, and how every operation scales with input size.

**Short version:** every operation is linear in the size of the input. Parsing into a dynamic tree is within 20 percent of `encoding/json`. Typed `Marshal` and `Unmarshal` are about 2.3x and 3x slower than `encoding/json`, which is one of the most optimized packages in the Go standard library. A 100 item inventory file (13 KB) encodes in 0.13 ms and decodes in 0.3 ms.

## Setup

| | |
| --- | --- |
| Machine | Apple M2, macOS, `darwin/arm64` |
| Go | 1.27.1 |
| Method | `go test -bench . -benchmem -count 6`, median of 6 runs |
| Payload | an inventory with 100 items, each with an id, name, weight, 3 tags, a 2 entry map and an optional owner |
| Payload size | 13.0 KB as compact RON, 13.8 KB as compact JSON |

The same Go values are used for both libraries, so the numbers compare like for like. The benchmarks live in [`bench_test.go`](https://github.com/peltonapp/rustyon-go/blob/main/bench_test.go). Run them yourself with:

```sh
make bench
# or
go test -run '^$' -bench . -benchmem -count 6 .
```

Absolute numbers depend on your machine. The ratios between rustyon and `encoding/json` are what to look at.

## rustyon compared to encoding/json

### Time per operation

Lower is better. Microseconds per operation on the 100 item payload.

```mermaid
xychart-beta horizontal
    title "Time per operation, 100 items (us, lower is better)"
    x-axis ["Marshal ron", "Marshal json", "Unmarshal ron", "Unmarshal json", "Parse ron", "Parse json", "Format ron", "Indent json"]
    y-axis "microseconds" 0 --> 320
    bar [131, 56, 298, 99, 240, 206, 266, 32]
```

| Operation | rustyon | encoding/json | Ratio |
| --- | ---: | ---: | ---: |
| Marshal (Go struct to text) | 131 us | 56 us | 2.3x |
| Unmarshal (text to Go struct) | 298 us | 99 us | 3.0x |
| Parse into a dynamic tree (`Parse` vs `Unmarshal` into `any`) | 240 us | 206 us | 1.17x |
| Pretty print (`Format` vs `json.Indent`) | 266 us | 32 us | 8.4x |

### Throughput

Higher is better.

```mermaid
xychart-beta horizontal
    title "Throughput, 100 items (MB/s, higher is better)"
    x-axis ["Marshal ron", "Marshal json", "Unmarshal ron", "Unmarshal json", "Parse ron", "Parse json", "Format ron", "Indent json"]
    y-axis "MB/s" 0 --> 450
    bar [99, 247, 44, 140, 54, 67, 49, 439]
```

### Memory

Allocations per operation. Fewer allocations mean less garbage collector work.

```mermaid
xychart-beta horizontal
    title "Allocations per operation, 100 items (lower is better)"
    x-axis ["Marshal ron", "Marshal json", "Unmarshal ron", "Unmarshal json", "Parse ron", "Parse json", "Format ron", "Indent json"]
    y-axis "allocations" 0 --> 4000
    bar [2380, 403, 3626, 879, 2769, 3340, 1719, 0]
```

| Operation | rustyon | encoding/json |
| --- | ---: | ---: |
| Marshal | 107 KB, 2380 allocs | 18 KB, 403 allocs |
| Unmarshal | 165 KB, 3626 allocs | 63 KB, 879 allocs |
| Parse (dynamic) | 118 KB, 2769 allocs | 119 KB, 3340 allocs |
| Format / Indent | 311 KB, 1719 allocs | 7 B, 0 allocs |

### Why the gaps exist

- **Marshal and Unmarshal go through a tree.** rustyon converts Go values to a [`Value`](Value-Tree) tree and prints it, and parses text into a tree before filling Go values. `encoding/json` streams directly between bytes and Go values. The tree costs one allocation per value but keeps the encoder, decoder, formatter and `Value` API consistent with each other.
- **Parsing alone is close.** When both libraries build a dynamic tree, rustyon is within 20 percent of `encoding/json` and allocates less.
- **`Format` does far more than `json.Indent`.** `json.Indent` reindents bytes without understanding them. `Format` fully validates the document (including literal ranges and extensions), keeps every comment in place, and decides layout per collection. It is not a like for like comparison; it is shown so you know what to expect.
- **RON is richer.** Enum variants, struct names, raw strings, number bases and 128-bit integers all need handling that JSON does not have.

## Scaling

Inventories with 10, 100, 1,000 and 10,000 items (1.3 KB to 1.35 MB of RON). If an operation is linear, its throughput stays constant as the input grows.

```mermaid
xychart-beta
    title "Throughput by input size (MB/s, flat means linear)"
    x-axis ["10 items", "100 items", "1,000 items", "10,000 items"]
    y-axis "MB/s" 0 --> 110
    line [94.8, 98.9, 96.5, 97.4]
    line [41.8, 43.7, 42.9, 40.8]
    line [47.0, 48.6, 50.5, 48.3]
```

Lines from top to bottom: Marshal, Format, Unmarshal.

| Items | RON size | Marshal | Unmarshal | Format |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 1.3 KB | 0.014 ms | 0.031 ms | 0.028 ms |
| 100 | 13 KB | 0.13 ms | 0.30 ms | 0.27 ms |
| 1,000 | 132 KB | 1.37 ms | 3.09 ms | 2.62 ms |
| 10,000 | 1.35 MB | 13.9 ms | 33.3 ms | 28.1 ms |

Each 10x increase in input gives a 10x increase in time. There is no superlinear behavior, even at the largest size.

## Complexity

`n` is the size of the input in bytes, `v` the number of values, `d` the nesting depth, `m` the number of entries in a map, `f` the number of fields in a struct.

### Time

| Operation | Complexity | Notes |
| --- | --- | --- |
| Lexing | O(n) | Single forward pass with at most 3 bytes of lookahead. Raw strings search for their closing delimiter once. |
| `Parse`, `ParseDocument`, `Valid` | O(n) | Recursive descent with one token of lookahead. |
| `Unmarshal`, `Decoder.Decode` | O(n) | Parse, then one pass over the tree. Struct fields are found with a hash lookup. |
| `Marshal`, `Encoder.Encode` | O(n + sum of m log m) | One pass over the Go value plus sorting the keys of each Go map, so output is deterministic. |
| `Format`, `FormatIndent` | O(n) | Lex, build a small syntax tree with comments, print. |
| `ToValue`, `FromValue` | O(v) | Like `Marshal` and `Unmarshal` without the text step. |
| `Equal` | O(v) | Visits each value once. |
| `Struct.Get`, `Struct.Set` | O(f) | Linear scan, fields keep their source order. |
| `Map.Get`, `Map.Set` | O(m) | Linear scan, entries keep their source order and keys can be any value. |
| Enum and unit enum lookups | O(1) | Hash lookups on an immutable snapshot, no locks. |
| `RegisterEnum`, `RegisterUnitEnum` | O(total registered variants) | Copy on write. Meant for program start. |
| `ronjson.ToJSON`, `ronjson.FromJSON` | O(n) | One parse and one print. |
| Syntax error position | O(n) | Line and column are computed from the byte offset only when an error is reported, which keeps the happy path fast. |

The first time a Go type is encoded or decoded, its fields and interface methods are inspected with reflection, which is O(f). The result is cached for the lifetime of the program.

### Memory

| Operation | Extra memory |
| --- | --- |
| `Parse` | O(n) for the tree, plus O(d) stack |
| `Unmarshal` | O(n) for the intermediate tree, plus the Go values themselves |
| `Marshal` | O(n) for the tree and the output buffer |
| `Format` | O(n): 12 bytes per token, plus one node per collection and item |
| Nesting | at most 1000 levels; deeper input is a syntax error, so hostile input cannot exhaust the stack |

## Hostile input

The parser, decoder and formatter are fuzzed continuously in CI (`FuzzParse`, `FuzzFormat`, `FuzzUnmarshal`). Pathological inputs stay linear:

| Input | Size | `Parse` | `Format` |
| --- | ---: | ---: | ---: |
| 999 nested `(` | 2 KB | 0.5 ms | 0.6 ms |
| 100,000 nested block comments | 400 KB | 1.6 ms | 2.9 ms |
| 100,000 comments before a value | 700 KB | 4.3 ms | 29 ms |
| a list of 200,000 integers | 400 KB | 40 ms | 186 ms |

These numbers are from an earlier, unoptimized build, so current releases are faster. Inputs nested deeper than 1000 levels are rejected.

## Tips

- **Decode into concrete types**, not `any`. Typed decoding skips building `map[string]any` and `[]any`.
- **Reuse an `Encoder`** for many values written to one stream.
- **Register enums once**, at program start. Registration copies the registry; lookups are free after that.
- **Use compact output** (`Marshal`) for machine to machine data. Pretty printing costs a little more and produces larger files.
- **Skip `Format` on hot paths.** It is meant for files people edit, not for data you just produced with `MarshalIndent`, which is already formatted.
