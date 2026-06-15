# IronRDP Fork vs Root Upstream — Deep Dive

_Generated 2026-06-14. Compares this fork against the **root** of the fork tree,
`Devolutions/IronRDP`, not the immediate parent._

## 1. Fork chain & method

```
Devolutions/IronRDP (root, master @ 90461444)
   └─ MuNeNiCK/IronRDP            (intermediate fork; origin of the egfx/keyboard commits)
        └─ LuukBlankenstijn/IronRDP
             └─ local working copy @ 541362cc  (+ uncommitted multimon == commit fed38692)
```

- **Branch point (merge-base):** `ba8b8b30` (upstream PR #1248).
- Upstream has advanced **69 commits** since; the fork adds **9 commits + 1 multimon commit** (10 logical changes).
- **Why a textual diff is misleading:** upstream rewrote the exact files the fork touches
  (`egfx/src/server.rs` ~693 lines changed, `pdu/cmd.rs` ~498, `pdu/avc.rs` ~98, `server/src/server.rs` ~347).
  `git cherry`/patch-id marks all 9 fork commits "unique" purely because of that rewrite. Every verdict
  below is a **semantic** comparison against upstream's *current* code (10-agent analyze/verify workflow +
  manual diff reads + spot-checks).
- **No fork work has been proposed upstream** — there are zero PRs to `Devolutions/IronRDP` from
  `MuNeNiCK` or `LuukBlankenstijn`.

## 2. The complete delta — verdict table

| # | Unit | Commits | vs current upstream | Upstream it? | Nature |
|---|------|---------|---------------------|--------------|--------|
| 1 | egfx AVC444v2 + explicit-encoding sender | `fd78abd4`, `e712fe0c` | **genuinely-absent** | **Yes** (new methods) | general feature |
| 2 | egfx AVC444 validation | `2ff5ecac`, `94921dc8`, `1a228bb0` | decode = **already upstream**; server guards = fork-only API | **No** (drop / keep local) | mixed |
| 3a | egfx tolerate unknown cap versions | `f5e486df` | **already upstream** (#1298+#1305) | **No — drop** | robustness |
| 3b | egfx ignore duplicate caps advertise | `deb51879` | **genuinely-absent** | **Yes** | robustness |
| 3c | egfx preserve client `AVC_DISABLED` | `5469bd14` | **genuinely-absent** | **Yes (highest value)** | correctness bug-fix |
| 4 | server expose client keyboard data | `541362cc` | **genuinely-absent** | **Yes** | general feature |
| 5 | advertise multi-monitor support | `fed38692` | **genuinely-absent** | **Yes, with gating** | general feature |

**One-line summary:** ~2 of the 10 changes are already in upstream (drop them); ~6 are genuinely missing
and worth upstreaming as small additive PRs; the rest are fork-local plumbing that only makes sense paired
with a fork-only API.

## 3. Per-unit detail

### Unit 1 — AVC444v2 + explicit-encoding sender  ✅ upstream as new methods
**What:** adds `send_avc444v2_frame()` (emits `Codec1Type::Avc444v2` instead of `Avc444`, same wire layout)
and `send_avc444_frame_with_encoding()` (caller picks the `Encoding` LC split and supplies the two H.264
streams directly); existing `send_avc444_frame` is refactored to delegate, behavior unchanged.
**Upstream:** only `send_avc420_frame` / `send_avc444_frame` exist; no v2, no explicit-encoding path. Genuinely absent.
**How to upstream (additive/non-breaking):** add the two new `pub fn`s on `GraphicsPipelineServer`; types are
`#[non_exhaustive]` (#1284) so new methods are SemVer-safe. Must be **re-authored** — upstream's
`send_avc444_frame` now uses exclusive rectangles (#1238) and `should_backpressure()` + QoE accounting.
**⚠ Fix while upstreaming:** the fork's `_with_encoding` path skips `supports_avc444()` and backpressure/QoE
guards — it can emit AVC444 to a client that didn't negotiate it. Move those guards into the shared helper so
every entry point enforces them.

### Unit 2 — AVC444 stream validation  ⛔ mostly drop / keep local
- `2ff5ecac` (decode bounds check before `split_at`) → **already upstream**, identical fix landed via
  **PR #1271** (`3dae1fba`, same fuzz-target provenance). Drop.
- `94921dc8` (empty H.264 payload tolerated) → upstream already decodes this (`data = src.remaining()`).
  Fork added only a test. Drop.
- `1a228bb0` (server-side guards + `compute_dest_rect_for_streams`) → sits on the **fork-only**
  `send_avc444_frame_with_encoding` API and guards **trusted local** server input, not a parse surface.
  Not a security gap; keep fork-local until/unless Unit 1's API is upstreamed (then fold these in).
- **Only standalone-upstreamable bit:** a one-line `if luma_regions.is_empty() { return None; }` on upstream's
  existing `send_avc444_frame`. Optional, minor.

### Unit 3 — egfx capability robustness  ✅ two of three
- **3a `f5e486df` (unknown cap versions) → already upstream.** Landed differently: **#1298** + **#1305**
  replaced `enum CapabilityVersion`/`TryFrom` with newtype `CapabilityVersion(u32)` + `RawCapabilitySet`
  whose `parsed()` returns `Ok(None)` for unknown versions. The fork's enum approach is *structurally
  incompatible* — don't carry it forward; **rebase `cmd.rs` onto the raw/typed split** to stop diverging.
- **3b `deb51879` (ignore duplicate advertise) → upstream it.** Upstream `handle_capabilities_advertise`
  re-runs unconditionally and pushes a **second `CapabilitiesConfirm` onto the wire** on a repeat advertise —
  a protocol-correctness issue, not just churn. Add the idempotent guard
  `if state == Ready && negotiated_caps == Some(&negotiated) { return; }` *before* `negotiated_caps` is updated.
- **3c `5469bd14` (preserve client `AVC_DISABLED`) → upstream it; highest-value fix.** Upstream `intersect_flags`
  does plain `cf & sf`, dropping the client's `AVC_DISABLED` when server caps omit it; since
  `from_capability_set` derives `avc444/avc420 = !AVC_DISABLED`, **the server then sends AVC the client can't
  decode** (black screen). Fix: `(cf & sf) | (cf & <Vxx>Flags::AVC_DISABLED)` per arm. The V10_4-flag reuse for
  V10_5/V10_6 matches upstream's own grouping — not a bug. Ship with the included tests. Direction-correct per
  [MS-RDPEGFX] (`AVC_DISABLED` is a client→server signal).

### Unit 4 — Expose client keyboard data  ✅ upstream cleanly
**What:** new `pub struct ClientKeyboardData { keyboard_layout, keyboard_type, keyboard_subtype,
keyboard_functional_keys_count }` captured from the GCC core block, threaded through `AcceptorResult`, and
delivered via a **default-impl** trait method `RdpServerInputHandler::client_keyboard_data()` (so existing
implementors don't break). hypr-rdp needs the client layout/type to pick the right server-side keymap.
**Upstream:** `AcceptorResult` exposes only `credentials`; handler has only `keyboard`/`mouse`. Absent.
**How to upstream (additive/non-breaking):** mirror upstream's **own precedent** — it added
`credentials: Option<Credentials>` to `AcceptorResult` from the same handshake. Do the identical thing for
`client_keyboard_data`. The trait default-method is already upstream-friendly. Re-author the `server.rs`
delivery hook (file moved ~+347 lines via #1319). Optionally `#[non_exhaustive]` the struct per #1284.
The fork diff is the cleanest of the set; only `server.rs` needs hand-replacement.

### Unit 5 — Advertise multi-monitor support  ✅ upstream, but gate it first
**What (3 layers):** (1) DisplayControl caps `new(16, …)` instead of `new(1, …)`; (2) acceptor gains a
`monitors` field + `set_monitor_layout()` and sends the real Server Monitor Layout PDU (empty ⇒ original
single-monitor fallback), **and unconditionally sets `EXTENDED_CLIENT_DATA_SUPPORTED`**; (3) `RdpServerDisplay`
gains a default `monitor_layout() -> Vec<gcc::Monitor>` returning empty.
**Upstream:** all single-monitor defaults intact (`ResponseFlags::empty()`, `new(1,…)`, no `monitor_layout()`).
Open **PR #1373 "honor the client-requested desktop size" solves a *different* problem** (adopting the client's
single desktop resolution) and does not advertise multimon.
**How to upstream (additive/non-breaking) — the parts (1) and (2)-flag are *not* currently opt-in and must be gated:**
- Trait method + `set_monitor_layout()` setter: additive, default preserves today's behavior. ✅
- **Gate `EXTENDED_CLIENT_DATA_SUPPORTED` on a non-empty layout (or explicit opt-in)** — setting it always
  changes the negotiation contract for *every* server (clients start sending extended GCC data).
- **Make the DisplayControl `16` configurable / conditional**, not a hardcoded bump of the reference server.
- **Coordinate with PR #1373** — it edits the same `Acceptor` struct/constructors and `RdpServerBuilder`;
  re-author on top of it.
**⚠ Robustness gaps to close:** the handler-supplied `gcc::Monitor` list is sent verbatim with no validation
(single PRIMARY? count ≤ advertised? overlapping rects?); and the path advertises extended client data but never
consumes the client's reported monitor geometry (server dictates layout — fine for hypr-rdp, worth documenting).

## 4. Action plan (prioritized)

**Drop / rebase away (already upstream):**
1. `f5e486df` — rebase `cmd.rs` onto upstream's `RawCapabilitySet` split (#1298/#1305).
2. `2ff5ecac`, `94921dc8` (decode side) — already covered by #1271.

**Upstream as small, additive PRs (re-authored against current upstream):**
1. **`5469bd14` preserve `AVC_DISABLED`** — clearest correctness bug; smallest, safest PR. _Do first._
2. **`541362cc` keyboard data** — mirrors the `credentials` precedent; clean.
3. **`fd78abd4`+`e712fe0c` AVC444v2/explicit sender** — add guards in the shared helper.
4. **`deb51879` duplicate-advertise guard** — prevents an extra on-wire `CapabilitiesConfirm`.
5. **`fed38692` multimon** — last; needs gating + validation + PR #1373 coordination.

**Keep fork-local:** `1a228bb0` server-side AVC444 send guards (bound to the fork-only configurable send API).

**Strongly recommended:** rebase the fork onto current `upstream/master`. It sheds the two already-landed
changes, adopts the `RawCapabilitySet` model, and shrinks the egfx `server.rs`/`pdu` divergence so the
remaining real changes stop colliding with upstream's rework on every pull.
