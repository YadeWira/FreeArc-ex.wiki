# Benchmarks

arc-ex against the original `arc.exe` 0.67.1 with the same presets. Every archive was extracted
again and compared with the input (all identical).

## Setup

| | |
|---|---|
| arc-ex | commit `d7615bd`, Release build, GCC 14.2, Linux x64 |
| arc.exe | 0.67.1 (March 2021 build), under wine 10.0 |
| machine | Xeon E5-2697A v4, 64 threads, 157 GB RAM, Debian 13; shared machine, about 27 of 64 threads busy |
| method | wall-clock time of `a` and `x`, one run, default `-mt` (all 64 CPUs: the 3+ CPU variant of each preset), 2026-12-02 |
| enwik8 | the first 100,000,000 bytes of the English Wikipedia dump (text) |
| mixed | 55 files, 28,087,696 bytes, from the shared test corpus: executables, documents, images, audio, archives, text |

Speeds are MB/s of input (10^6 bytes per second). Sizes are whole archives.

## Results

| set | preset | arc-ex bytes | ratio | comp | extract | arc.exe bytes | ratio | comp | extract |
|---|---|---|---|---|---|---|---|---|---|
| enwik8 | `-m1` | 39,484,985 | 39.48% | 59.7 | 113.5 | 39,485,052 | 39.49% | 32.4 | 90.3 |
| enwik8 | `-m2` | 26,576,265 | 26.58% | 16.6 | 8.7 | 26,831,931 | 26.83% | 34.7 | 46.9 |
| enwik8 | `-m3` | 24,794,914 | 24.79% | 8.1 | 6.9 | 25,221,363 | 25.22% | 28.6 | 33.7 |
| enwik8 | `-m4` | 23,847,041 | 23.85% | 6.4 | 5.3 | 24,285,487 | 24.29% | 23.8 | 31.9 |
| enwik8 | `-m5` | 23,020,304 | 23.02% | 3.3 | 3.1 | 23,020,675 | 23.02% | 2.8 | 3.7 |
| enwik8 | `-m6` | 21,658,986 | 21.66% | 3.4 | 3.7 | 21,659,591 | 21.66% | 2.7 | 3.8 |
| enwik8 | `-m7` | 21,658,986 | 21.66% | 3.2 | 3.6 | 21,659,591 | 21.66% | 2.7 | 3.3 |
| enwik8 | `-m8` | 21,658,986 | 21.66% | 3.2 | 3.7 | 21,659,591 | 21.66% | 3.1 | 3.3 |
| enwik8 | `-m9` | 21,658,986 | 21.66% | 3.1 | 3.4 | 21,659,591 | 21.66% | 2.5 | 3.1 |
| mixed | `-m1` | 12,766,076 | 45.45% | 49.9 | 98.3 | 12,775,641 | 45.48% | 25.0 | 40.6 |
| mixed | `-m2` | 12,022,514 | 42.80% | 25.0 | 60.3 | 12,014,023 | 42.77% | 8.3 | 23.7 |
| mixed | `-m3` | 11,473,481 | 40.85% | 13.2 | 40.0 | 11,462,038 | 40.81% | 6.0 | 17.4 |
| mixed | `-m4` | 11,161,592 | 39.74% | 6.3 | 37.0 | 11,149,183 | 39.69% | 4.2 | 13.4 |
| mixed | `-m5` | 10,946,310 | 38.97% | 3.5 | 21.7 | 10,950,496 | 38.99% | 3.8 | 14.0 |
| mixed | `-m6` | 10,897,488 | 38.80% | 2.5 | 19.0 | 10,892,417 | 38.78% | 2.9 | 13.3 |
| mixed | `-m7` | 10,897,488 | 38.80% | 2.5 | 21.5 | 10,892,417 | 38.78% | 2.9 | 12.0 |
| mixed | `-m8` | 10,897,488 | 38.80% | 2.8 | 18.3 | 10,892,417 | 38.78% | 2.8 | 12.0 |
| mixed | `-m9` | 10,897,488 | 38.80% | 2.3 | 15.4 | 10,892,417 | 38.78% | 2.7 | 12.1 |

## Reading the numbers

- **Size**: the same blocks and methods as `arc.exe` at every level (see
  [[Compression levels|Compression-levels]]); sizes are within 0.1% except text at `-m2`…`-m4`,
  where arc-ex writes 1-2% less: GRZip gets whole 8 MB blocks, while `arc.exe` sometimes passes it
  shorter ones. Each program reads the other's archives.
- **Speed**: the codecs of arc-ex still run on one thread; `arc.exe` gives `4x4`, `grzip` and
  `lzma` every CPU. That is why text at `-m2`…`-m4` (GRZip) is 2 to 6 times slower in arc-ex.
  Turning threads on needs FreeArc's memory limiting first (a known gap, see
  [[Safety and robustness|Safety-and-robustness]]).
- From `-m5` up (PPMd for text), enwik8 speeds are within 25% either way.
- At `-m1`, and extracting the mixed set, arc-ex is faster (up to 3 times); part of `arc.exe`'s time
  there is wine's start-up and file access.
- `-m6`…`-m9` give the same size on these sets: their text method is the same, and the larger `rep`
  and `lzma` dictionaries only help with inputs larger than these.
- One run on a shared machine: differences under about 10% are noise.

## Repeating it

For each set and each preset `-m1`…`-m9`, time `a` and `x`, compare the extracted tree with the
input, and run the same two commands with `wine Arc.exe`:

    arc-ex a o.arc sets/enwik8 -m5
    arc-ex x o.arc -dpout && diff -r sets/enwik8 out/sets/enwik8
