# Agent & OpenCode Instructions

- `sovereign_game.html` is a single self-contained `~385 KB` file with all HTML, CSS, JavaScript, country data, 892 manifesto pledges, and an embedded Blood WebAssembly binary (`BLOOD_WASM_B64`).
- Keep `sovereign_game.html` self-contained (offline, no external CDN dependencies).
- Preserve the dark obsidian + antique gold visual theme (`#0a0b0d`, `#121417`, `#d4af63`, `#34d399`, `#ef4444`).
- Only edit `sovereign-blood/lib.blood` if changing the WASM simulation math; otherwise edit `sovereign_game.html` directly without requiring the Blood toolchain.
- If you edit `sovereign-blood/lib.blood`, run `blood check`, `blood test`, and `blood build sovereign --target wasm32-unknown-unknown --emit cdylib --opt s`, then re-embed the base64 output into `BLOOD_WASM_B64`.
- On mobile viewports (`< 520px`), `.setup-screen` must stay in normal document flow (with `.app-frame.setup-open` hiding background game chrome) to avoid Android WebView clipping.
