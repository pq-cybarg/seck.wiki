# TUI

`seck tui` opens a saved report in a three-pane ratatui viewer. No-mouse by design; everything via the keyboard.

```sh
seck analyze ./project --output=json > report.json
seck tui report.json
```

## Layout

```
┌─ inputs ────────┬─ findings ─────────────────────────────────────┐
│ src/main.rs     │ [HIGH risk] hardcoded credentials in src/auth  │
│ src/auth.rs   ▶ │   evidence: "API_KEY = \"sk-…\"" (auth.rs:14)  │
│ src/lib.rs      │                                                │
│ Cargo.toml      │ [MED  behavior] writes to /tmp on startup      │
│                 │   evidence: …                                  │
│                 │                                                │
│                 │ [NOTE] uses serde_yaml (deprecated)            │
│                 │   evidence: Cargo.toml                         │
└─────────────────┴────────────────────────────────────────────────┘
┌─ raw JSON (j/k to scroll) ─────────────────────────────────────────┐
│ {                                                                  │
│   "invocation": { "sandbox_mode": "B", ... },                      │
│   ...                                                              │
└────────────────────────────────────────────────────────────────────┘
  q quit  ←→ switch pane  ↑↓ select  enter expand  / search  ? help
```

## Keybindings

| Key | Action |
|---|---|
| `q` or `Esc` | quit |
| `←` `→` or `h` `l` | switch between input list / findings / raw JSON |
| `↑` `↓` or `j` `k` | move selection within the focused pane |
| `g` / `G` | top / bottom of pane |
| `Enter` | expand the selected finding |
| `/` | search (regex over all panes) |
| `n` / `N` | next / previous match |
| `?` | toggle help |

No mouse handling is registered. This is intentional — a malicious report cannot affect terminal state via mouse-tracking escape sequences if we don't enable mouse mode.

## Sanitization

Every byte from the report that lands on screen passes through `seck-report::sanitize::sanitize_str`:

1. Decode UTF-8 (replacing invalid sequences with U+FFFD).
2. Strip ANSI CSI sequences (`ESC [`).
3. Strip OSC sequences (`ESC ]`) including OSC 8 hyperlinks.
4. Strip BiDi-overriding code points (U+202A..U+202E, U+2066..U+2069) — Trojan Source mitigation.
5. Strip zero-width code points (U+200B/C/D, U+FEFF).
6. Strip all other C0/C1 control codes except `\n` and `\t`.

Seven unit tests in `crates/seck-report/src/sanitize.rs` cover each class. The same sanitizer feeds the [[Web UI]] before HTML-escaping.

## Why ratatui, no mouse, why this layout

- **ratatui** is small, pure-Rust, no FFI to ncurses.
- **No mouse** because enabling `crossterm`'s mouse mode emits mouse-tracking escape sequences and accepts them back — that's an active control channel a hostile report can exploit. We never enable it.
- **Three panes** because that's what the report has — inputs, findings, raw — and a hierarchical view obscures the actual structure.

## See also

- [[Web UI]] — same sanitizer, browser rendering
- [[Architecture]]
