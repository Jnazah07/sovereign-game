# SOVEREIGN

A vertical, mobile-first political, military, intelligence, and diplomatic strategy game powered by a **Blood 0.0.30** WebAssembly kernel embedded inside a single self-contained HTML file.

## Files

- `sovereign_game.html` — Complete self-contained game (UI, CSS, JS, 29 nations, 892 unique manifesto pledges, embedded `BLOOD_WASM_B64` kernel). Open directly in any browser.
- `sovereign-blood/` — Blood 0.0.30 WASM kernel source and compiled output:
  - `package.blood` — Package manifest (`ffi: Ffi { symbols: ["sovereign_*"] }`)
  - `lib.blood` — Core simulation kernel (`sovereign_apply_approval`, `sovereign_debt_grade`, `sovereign_clamp_defcon`, `sovereign_required_seats`, `sovereign_can_pass_bill`, `sovereign_manifesto_credibility`, `sovereign_manifesto_load`)
  - `sovereign.wasm` — Compiled `wasm32-unknown-unknown` binary (`~1.4 KB`, zero-GC)
  - `AGENTS.md` — Blood toolchain instructions

## Running Locally

Open `sovereign_game.html` directly in a browser — no build step or server required.

## Quick Start with OpenCode

```bash
git clone https://github.com/Jnazah07/sovereign-game.git
cd sovereign-game
opencode
```

## Rebuilding the Blood WASM Kernel (Optional)

Only needed if you modify `sovereign-blood/lib.blood`:

```bash
cd sovereign-blood
blood check
blood test
blood build sovereign --target wasm32-unknown-unknown --emit cdylib --opt s
```

Then base64-encode `sovereign.wasm` and update `BLOOD_WASM_B64` in `sovereign_game.html`.
