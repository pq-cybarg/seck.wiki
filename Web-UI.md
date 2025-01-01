# Web UI

`seck web` serves a saved JSON report as a static HTML page over loopback. Single-use token in the URL; strict CSP; no JavaScript.

```sh
seck analyze ./project --output=json > report.json
seck web report.json
# → seck web ready at http://127.0.0.1:54321/r/a3f...d8c (loopback only, single-use)
```

## Security properties

| Property | How |
|---|---|
| **No remote access** | `--bind` defaults to `127.0.0.1:0` (random port); refuses any non-loopback bind address. `crates/seck-web::bind::resolve_bind` is the gate. |
| **Single-use** | The URL contains a 32-byte random token. After the first GET, the server invalidates the token and shuts down. `?token=` query is rejected; token is in the path so it's not in Referer. |
| **No JS** | `Content-Security-Policy: default-src 'none'; style-src 'self'; img-src 'self'`. No `<script>` anywhere. |
| **No external assets** | All CSS is inline-styled (`style="..."`); no fonts, no images. CSP covers it. |
| **Output sanitized** | Every field from the report goes through `seck-report::sanitize` → strips ANSI / OSC 8 / BiDi / ZWJ before HTML-escaping. The sanitizer is the same one the TUI uses. |
| **Cross-Origin-Opener-Policy: same-origin** | so cross-tab attacks can't reach the loopback origin. |
| **X-Content-Type-Options: nosniff** | |
| **Referrer-Policy: no-referrer** | |

## Test coverage

`crates/seck-web/tests/web.rs`:

- `resolve_bind_refuses_non_loopback` — `8.8.8.8:0` rejected.
- `csp_has_default_src_none` — header set.
- `no_inline_script` — rendered HTML never contains `<script`.
- `injection_html_escaped` — a report field containing `<script>alert(1)</script>` renders as `&lt;script&gt;alert(1)&lt;/script&gt;` and never as raw.

## What the page shows

- Invocation metadata (nonce SHA3, backend, model, profile hash, deterministic flag)
- Inputs table (path / SHA3 / size / type)
- Findings, grouped by category (behavior / risk / note) and confidence
- The full raw JSON (collapsed by default; click to expand)

## Architecture

```
seck-cli web subcommand
  └─ seck-web::serve(bind_addr, report)
       ├─ bind::resolve_bind  — refuses non-loopback
       ├─ token::generate     — 32-byte CSPRNG
       ├─ render::render(&report)  — produces sanitized HTML string
       └─ axum::serve         — one GET route, then graceful shutdown
```

`seck-web` does NOT load reports from disk — the report is passed in as a `seck_report::schema::Report` value. The CLI parses the JSON file once and hands the structured value to the server. So there's no path-traversal surface on the web layer.

## See also

- [[TUI]] — same sanitizer, terminal UI
- [[CLI Reference#seck-web]]
