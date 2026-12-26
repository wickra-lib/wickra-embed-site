# About wickra-embed

wickra-embed runs the Wickra indicator math where there is no operating system and
no heap: microcontrollers, FPGA soft-cores, HFT co-processors. Every update is O(1)
with a bounded worst-case latency, uses fixed-capacity buffers (no allocation), and
produces the **byte-for-byte identical** value the std `wickra-core` produces on a
server — verified by a parity test suite.

## What makes it different

- **No OS, no heap.** A `#![no_std]`, allocation-free crate. Every indicator is a
  fixed-size state machine that lives on the stack or in a static — it runs on a
  microcontroller with a few KB of RAM.
- **O(1), bounded latency.** Every update is constant-time with a bounded worst
  case, the property a hard-real-time or HFT hot loop needs.
- **Byte-for-byte identical.** Each indicator matches its std `wickra-core`
  counterpart exactly, pinned by a parity corpus in CI, so the bare-metal path and
  the cloud path never disagree.
- **Rust core + C ABI.** A Rust `#![no_std]` crate (`wickra-embed-core`) plus a C ABI
  header and static library, so it drops into a Rust firmware project or any C / C++
  toolchain.

## What it ships

The v0.1 line ships five verified no-alloc indicators — `Sma`, `Ema`, `Rsi`, `Atr`
and `Roc` — the distillation of the `wickra-core` math down to what runs with no
heap. More follow as they are made allocation-free and parity-verified.

## Why it exists

The full Wickra library assumes `std` and an allocator. wickra-embed is the
bare-metal distillation of that same math, so a strategy can compute the exact same
signals on a microcontroller at the edge as it does in the cloud — no reimplementation,
no drift.

## Open source

The crate, its C header and the parity tests against `wickra-core` are on
[GitHub](https://github.com/wickra-lib/wickra-embed). License:
[MIT](https://github.com/wickra-lib/wickra-embed/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-embed/blob/main/LICENSE-APACHE).

## Disclaimer

wickra-embed computes indicator values on-device; what the firmware does with them is
the firmware's responsibility.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
