# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A libsigrokdecode protocol decoder (PD) for the DShot RC hobby motor protocol. It is loaded by PulseView and `sigrok-cli` from this directory. Protocol reference: https://brushlesswhoop.com/dshot-and-bidirectional-dshot/

## Install / run loop

The repo lives at its install path: `~/.local/share/libsigrokdecode/decoders/dshot/`. The directory name `dshot` must match `Decoder.id` in `pd.py`; sigrok discovers decoders by directory.

There are no build, lint, or test commands — it is pure Python loaded by sigrok at runtime. To pick up changes:

- PulseView: restart the application (decoders are loaded once at startup).
- `sigrok-cli` example: `sigrok-cli -i capture.sr -P dshot:din=D0 -A dshot` (add `:dshot_rate=600:bidir=True` to set options).

The active sample file in this directory is `.pvs` (PulseView session); open it in PulseView to reproduce decoding against the reference capture.

## Architecture

Two files matter: `__init__.py` (registers `Decoder`) and `pd.py` (the implementation). Everything else is metadata.

`pd.py` is a single `srd.Decoder` subclass, `api_version = 3`. The decode loop is **edge-driven**, not sample-clocked:

- `start()` precomputes `samples_pp` (samples per bit period) and `samples_toreset` (3× period — the inter-frame gap heuristic) from `samplerate` × the rate-derived `dshot_period`.
- `decode()` calls `self.wait([...])` with three conditions in priority order: rising edge, falling edge, and a `skip` of `samples_toreset` samples used as the end-of-packet timeout. **Bidirectional DShot inverts line polarity**, so the rising/falling matchers are swapped when `bidir=True`. Do not "fix" this by normalizing — the swap is the polarity handling.
- A bit is measured by its high-time / period ratio (`> 0.5` → 1, per the T0H ≈ 33% / T1H ≈ 66% spec). `handle_bit` emits the bit annotation and returns `[ss, es, bit]`. `handle_bits` runs once 16 bits have accumulated.

Frame layout (16 bits, MSB first as collected):
- bits 0..10 = throttle (≥ 48) or command (< 48)
- bit 11 = telemetry request
- bits 12..15 = 4-bit CRC

CRC is `(value ^ value>>4 ^ value>>8) & 0x0F` over the first 12 bits. **Bidirectional mode inverts the CRC** (`~(...) & 0x0F`); standard mode does not. Only the comparison-and-error path uses bidirectional vs. not — both branches compute the CRC, so editing one without the other will silently break parity.

Annotation rows are fixed and indexed by position in the `annotations` tuple — adding a new annotation type means appending to `annotations` *and* adding its index to the right `annotation_rows` entry. Current indices: 0=bit, 1=cmd, 2=throttle, 3=crc, 4=error, 5=telem.

## Conventions worth knowing

- Throttle/command annotation is rendered with a trailing `d` (e.g. `0048d`) to mark it as decimal; CRCs are rendered as 4-bit binary. This is intentional formatting, not a bug.
- The `log` option exists in the schema but is not wired up in `decode()` — leave it alone unless implementing it.
- Commented-out `self.oldpin` / `self.ss_packet` / `self.bits` lines in `reset()` are remnants of the pre-api_v3 implementation; the api_v3 rewrite uses the `currbit_ss` / `currbit_es` state machine in `decode()` instead. Don't reintroduce the old fields.
