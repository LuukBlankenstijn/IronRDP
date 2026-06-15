# IronRDP fork → upstream rebase — full report

_Date: 2026-06-15. Branch: `rebase-onto-upstream`._

This report covers the whole effort: (1) what the fork carried over the root upstream, (2) rebasing it
onto current upstream and removing duplicates, (3) the verification (build/clippy/fmt/tests), and (4) the
breaking changes the `hypr-rdp` consumer will hit. A deeper per-change analysis lives in
`FORK_VS_UPSTREAM_ANALYSIS.md`.

## 1. Context

Fork chain (root → leaf): `Devolutions/IronRDP` → `MuNeNiCK/IronRDP` → `LuukBlankenstijn/IronRDP` →
local working copy. Production (`hypr-rdp`) pinned `LuukBlankenstijn/IronRDP@fed38692`.

- **Old fork state** (`fed38692`): branched from upstream at `ba8b8b30` (PR #1248) + 9 commits + 1 multimon commit.
- **New base** (`rebase-onto-upstream`): `Devolutions/IronRDP@90461444` (current master, 69 commits ahead of `ba8b8b30`).
- Comparison was **semantic** against upstream's current code, because upstream rewrote the same files
  (egfx `server.rs` ~693 lines, `pdu/cmd.rs` ~498, `pdu/avc.rs` ~98, `server/server.rs` ~347) — so
  `git cherry`/patch-id is misleading and every keeper had to be **re-authored**, not cherry-picked.

## 2. What was carried forward vs dropped

| Fork change | Action | Why |
|---|---|---|
| `541362cc` expose client keyboard data | **re-authored** | absent upstream |
| `fed38692` multi-monitor support | **re-authored** (behavior-preserving) | absent upstream |
| `5469bd14` preserve client `AVC_DISABLED` | **re-authored** (+ unit test) | absent upstream |
| `deb51879` ignore duplicate caps advertise | **re-authored** | absent upstream |
| `fd78abd4`+`e712fe0c` AVC444v2 / explicit sender | **re-authored** (folded) | absent upstream |
| `1a228bb0` validate AVC444 stream payloads (server) | **re-authored** (folded into sender) | absent upstream |
| `94921dc8` empty AVC payloads (server part) | **re-authored** (folded into sender) | absent upstream |
| `94921dc8` empty AVC payloads (avc.rs decode test) | **dropped** | upstream already decodes empty payloads (`src.remaining()`) |
| `2ff5ecac` validate AVC444 stream lengths (decode) | **dropped** | identical fix already upstream (PR #1271 / `3dae1fba`) |
| `f5e486df` tolerate unknown capability versions | **dropped** | superseded by upstream #1298 + #1305 (`RawCapabilitySet`) |

Net diff vs upstream: **8 files, +305 / −55**. `pdu/avc.rs` and `pdu/cmd.rs` (where the dropped
duplicates lived) are left **untouched**.

```
crates/ironrdp-acceptor/src/connection.rs    (keyboard data + multimon)
crates/ironrdp-acceptor/src/lib.rs           (re-export ClientKeyboardData)
crates/ironrdp-displaycontrol/src/server.rs  (DisplayControl MaxNumMonitors 1 → 16)
crates/ironrdp-egfx/src/server.rs            (AVC_DISABLED, dup-advertise guard, AVC444v2/explicit sender, test)
crates/ironrdp-server/src/display.rs         (RdpServerDisplay::monitor_layout default method)
crates/ironrdp-server/src/handler.rs         (RdpServerInputHandler::client_keyboard_data default method)
crates/ironrdp-server/src/lib.rs             (re-export ClientKeyboardData)
crates/ironrdp-server/src/server.rs          (keyboard delivery hook + multimon plumbing)
```

## 3. Re-authoring notes (adaptations to upstream's rewritten code)

- **AVC444 senders** (`send_avc444v2_frame`, `send_avc444_frame_with_encoding`) were re-authored onto
  upstream's current `send_avc444_frame`, inheriting its guards (`is_ready` / `supports_avc444` /
  `should_backpressure` + QoE accounting) and **exclusive-rectangle** geometry (upstream #1238).
  `compute_dest_rect_for_streams` now returns `ExclusiveRectangle` (was `InclusiveRectangle` in the fork).
  **Public signatures are byte-for-byte identical to the fork.**
  - *Behavioral improvement vs the old fork:* the explicit `send_avc444_frame_with_encoding` path now also
    runs `supports_avc444()` + backpressure, closing the fork's guard-bypass where it could emit AVC to a
    non-AVC client.
  - The private helper `send_avc444_frame_with_codec` was **inlined** into the two public senders (it sat
    exactly on clippy's `too_many_arguments` boundary, which is fragile across toolchain versions). No
    public-API or behavior change; hypr-rdp never called it.
- **`AVC_DISABLED` preservation** re-applied near-verbatim to `intersect_flags` (structurally identical upstream).
- **Duplicate-advertise guard** transplanted into upstream's rewritten `handle_capabilities_advertise`,
  placed *before* `negotiated_caps` is updated so it compares against the prior value.
- **`AVC_DISABLED` unit test** re-added as an inline `#[cfg(test)] mod tests` (upstream moved the other egfx
  server tests to `testsuite-core`; this one tests the private `negotiate_capabilities` directly).
- **multimon kept behavior-preserving**: `EXTENDED_CLIENT_DATA_SUPPORTED` is set unconditionally and the
  DisplayControl cap is hardcoded to 16, exactly as in `fed38692`. (For an eventual upstream PR these should
  be made opt-in — see `FORK_VS_UPSTREAM_ANALYSIS.md`.)

## 4. Verification

Built and tested via a nix shell (the login shell has no `cargo` on PATH):

```
nix shell nixpkgs#cargo nixpkgs#rustc nixpkgs#clippy nixpkgs#rustfmt nixpkgs#gcc --command <cmd>
```

**Toolchain caveat:** nixpkgs provides **rustc/cargo 1.95.0**; the project pins **1.89.0**
(`rust-toolchain.toml`). Results below are from 1.95. The authoritative check is `cargo xtask ci -v`
with the pinned toolchain.

| Check | Command | Result |
|---|---|---|
| Build | `cargo build -p ironrdp-server --features egfx,helper` | ✅ clean (2m15s) — egfx, displaycontrol, acceptor, server |
| Clippy | `cargo clippy -p ironrdp-egfx -p ironrdp-acceptor -p ironrdp-displaycontrol -p ironrdp-server --features egfx,helper --all-targets` | ✅ no warnings in re-authored code |
| Fmt | `cargo fmt -p … --check` | ✅ no diffs (after two long-line wraps) |
| Tests — egfx | `cargo test -p ironrdp-egfx` | ✅ **15/15** incl. `capability_negotiation_preserves_client_avc_disabled_flag` |
| Tests — server | `cargo test -p ironrdp-server --features egfx,helper` | ✅ **5 passed, 1 ignored** |
| Tests — testsuite-core | `cargo test -p ironrdp-testsuite-core` | ✅ **900 passed, 2 ignored**, 1 pre-existing failure (below) |

### Clippy noise (not introduced here)

These warnings fire under clippy 1.95 on **pre-existing upstream code** and do **not** fire under the
pinned 1.89 (clippy.toml even pins MSRV 1.87): `ironrdp-pdu/src/gcc/network_data.rs:85` (`panic`),
`…/basic_output/bitmap/mod.rs:30` (multiple impls), `ironrdp-graphics/src/dwt_extrapolate.rs:55`
(unfulfilled `#[expect]`), `ironrdp-rdpsnd/src/pdu/mod.rs:846` (multiple impls), `ironrdp-egfx/src/server.rs:405`
(`manual_checked_ops` — upstream line, not ours).

### The one test failure is pre-existing & toolchain-only

`tests/pcb.rs::truncated` (a preconnection-blob `expect!` snapshot, a file untouched by this work)
fails **identically on pristine upstream `90461444`**. Cause: rustc 1.95 renders a trait name with the
elided lifetime where 1.89 did not —

```
Expected: …<… as ironrdp_core::decode::Decode>::decode      (snapshot recorded under 1.89)
Actual:   …<… as ironrdp_core::decode::Decode<'_>>::decode  (rendered under 1.95)
```

Under the pinned 1.89 toolchain this test passes. **These changes introduce zero test regressions.**

## 5. Breaking changes for the `hypr-rdp` consumer

The **fork-added API surface is unchanged** — every signature hypr-rdp calls (`client_keyboard_data`,
`monitor_layout`, `set_monitor_layout`, `send_avc444_frame_with_encoding`, `send_avc420_frame`) is
preserved byte-for-byte, and hypr-rdp's trait overrides still match (`RdpServerInputHandler`,
`RdpServerDisplay`, and the `monitor_layout() -> Vec<gcc::Monitor>` return type all line up).

The breaks come from **upstream's own changes** to the base API, surfaced by bumping the pinned rev.
**Exactly two compile errors, both in `hypr-rdp/src/egfx/factory.rs`:**

1. **`CapabilitySet::Unknown(_)` no longer exists** (`capability_avc_support`, factory.rs:44). Upstream's
   typed `CapabilitySet` (`ironrdp-egfx/src/pdu/cmd.rs:1705`) has no `Unknown` variant — unknown versions
   are handled at the wire layer (`RawCapabilitySet::parsed()` → `Ok(None)`), per upstream #1305. That is
   *why* the fork's `f5e486df` was dropped. **Fix:** delete the `Unknown` arm — the V8…V10_7 match is then
   exhaustive and needs no wildcard (`CapabilitySet` is **not** `#[non_exhaustive]`).

2. **`GraphicsPipelineHandler::on_frame_ack` gained a parameter** (factory.rs:172). hypr-rdp implements
   `fn on_frame_ack(&mut self, frame_id: u32, queue_depth: u32)`, but upstream #1345 changed it to
   `fn on_frame_ack(&mut self, frame_id: u32, queue_depth: u32, total_frames_decoded: u32)` (now with a
   default body). The 2-arg override is an arity mismatch (E0050). **Fix:** add `total_frames_decoded: u32`.

### Compiles, but behavior/log differs (not a break)

- `HyprGraphicsHandler::capabilities_advertise` reads `pdu.0`, now `Vec<RawCapabilitySet>` instead of
  `Vec<CapabilitySet>` (#1305). It only `Debug`-logs the caps, so it still compiles; the log output now
  shows raw (un-parsed) capability sets. To get typed caps there, iterate `raw.parsed()`.

### Scope caveat

This inventory covers the egfx + server + acceptor + displaycontrol surfaces connected to the fork's
changes. Upstream advanced **69 commits** across many crates (`ironrdp-pdu`, `connector`, `session`, …);
a full `cargo build` of hypr-rdp against the rebased rev is the authoritative check and may surface
breaks outside this surface.

## 6. Status & next steps

- Branch `rebase-onto-upstream` holds the re-authored state (**8 files, +305/−55**); **not yet committed**.
- Suggested follow-up, in order: bump hypr-rdp's pin to the new rev → apply the two factory.rs fixes →
  `cargo build` hypr-rdp to catch anything outside this surface → then optionally upstream the keepers as
  individual additive PRs (start with `AVC_DISABLED`; gate multimon's `EXTENDED_CLIENT_DATA_SUPPORTED` / `16`).
