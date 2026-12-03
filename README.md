# tinycoder-web

The marketing site for the [TinyCoder inference engine](https://github.com/mgorshkov/tinycoder-inference) — a
from-scratch C++20/CUDA engine for GGUF and EXL3 checkpoints.

This repository is **a static, multi-page site**: plain HTML, one shared stylesheet, no build step, no
framework, no package manager and no external requests. The only JavaScript is two inline `<script>` blocks
that implement one theme switcher: one restores the saved theme before paint, the other wires the switch.
Every page works offline from this directory.

## Preview locally

```bash
cd tinycoder-web
python3 -m http.server
```

Open <http://localhost:8000>. Any static file server works; opening `index.html` directly with `file://` also
renders and follows the local links, but serving it is closer to production and avoids browser restrictions
on local assets.

## Pages

| Path | What it is |
|---|---|
| `index.html` | Home: the short pitch, what is new in 1.0.8, engine highlights, benchmark card links, CTA. |
| `engine.html` | The engine deep dive: kernels, cuBLAS, formats, model families, native GPU support, EXL3, the VS Code embedding. |
| `api.html` | Embedding `tinycoder_core` and the OpenAI-compatible TinyCoder OpenAI gateway. |
| `quickstart.html` | Build (one-shot and CMake), GPU support, run commands, formats and the fail-loud GPU behaviour. |
| `whats-new.html` | The 1.0.8 changes: native RTX 4090/5090, the issue-16 dead-GPU-path fix, per-card benchmarks, the CUDA 13.2 occupancy audit. |
| `benchmarks.html` | Benchmark hub: the four cards, the measurement method and the publication rules. |
| `bench-2080ti.html` | The published RTX 2080 Ti table, 11 configurations, with the llama.cpp / Prism / exllamav3 baselines. |
| `bench-3090.html` | The RTX 3090 reported table from the 2026-12-02 rented session, explicitly **reported, not published**. |
| `bench-4090.html` | Ada (sm_89) specifications and publication rules; **no numbers until the first published session**. |
| `bench-5090.html` | Blackwell (sm_120) specifications, the issue-16 context, publication rules, and **two reported rows, not published**. |
| `LICENSE.html` | The MIT License, served on the site. The footers link here; `LICENSE` remains the canonical plain-text file. |

Assets live in `assets/site.css` (one shared stylesheet) and `media/` (logo, favicon, touch icon). Do not
delete or rename anything in `media/`; the pages reference those exact filenames.

The tab and touch icons are `media/icon-color-32.png` and `media/icon-color-180.png`, derived from
`media/tinycoder.jpg` with transparent corners. Regenerate both from that tile if the logo changes;
`media/icon.svg` and `media/icon.png` are the earlier monochrome marks, kept for reference.

`favicon.ico` sits at the repository root, not in `media/`, because clients request `/favicon.ico` by path
regardless of the icons the pages declare. It holds 16, 32 and 48 px frames downscaled from
`media/icon-color-180.png` with premultiplied alpha, so it matches the coloured tab and touch icons;
regenerate it with them if the logo changes.

The site is published from the repository root, so anything the pages link to must be an HTML page — a plain
text file such as `LICENSE` is served as a download rather than rendered, which is why the footer links to
`LICENSE.html`. Keep `LICENSE.html` in step with `LICENSE`.

The top navigation is repeated in every page for the desktop links and for the CSS-only mobile menu. The
footer is repeated too. If a top-level page is added, update the nav (desktop and mobile), the footer and this
table in the same change.

## Themes

Light is the default. Every page carries a switch at the top right of the nav (`#theme-toggle`); the dark
choice is stored in `localStorage` under `tc-theme` and applied before first paint by the inline `<head>`
script, so a returning reader never sees a flash of light. Light values are the tokens in `:root`; the dark
values live in one block:

```css
html:is([data-theme="dark"], :has(#theme-toggle:checked)) { ... }
```

The `:has()` half is what makes the switch work with scripts disabled — the theme changes, it just is not
remembered between pages. It is wrapped in `:is()`, which is forgiving: a browser without `:has()` drops
only that argument and keeps the `data-theme` path, so a stored dark choice still applies. No
`prefers-color-scheme` query is used: light wins until the reader picks dark.

When adding a component, use tokens, never a raw colour. Every colour token must exist in both blocks
(layout and font tokens are theme-independent); a colour that only exists in one theme is invisible or
unreadable in the other.

## Benchmark pages

**One page per card, one baseline per card.** Numbers are never carried between cards.

- **RTX 2080 Ti** — the current `BENCHMARKS-2080TI.md` table. It is the full published table, not a
  winners-only selection: bold marks the faster engine in each column, including the rows the baseline wins.
  Copy the figures verbatim from the engine file; do not retype or round them.
- **RTX 3090** — the §1 table from `BENCHMARKS-3090.md`, explicitly **reported from a rented stand**, not
  published. The current table is the 2026-12-02 locked-clock session; the page must keep that label, and the
  engine file's rules still require a reproduced receipt before any row is called published.
- **RTX 4090** — card specifications, the publication rules and the receipt command, with **no rows**. The
  page stays empty until a session on that card passes the text gate, checks the native cubin and clears the
  physics check. Do not add estimates.
- **RTX 5090** — the same specification and rules page, plus **two reported rows** from a 2026-12-02
  contributor session (Ornith-1.5-9B and Qwen3.8-27B EXL3). They are explicitly **reported, not published**:
  no baseline was measured, and the missing clocks, measured roof and explicit self-test are named on the
  page. The remaining rows stay empty until a published session.

The per-card files in the engine repository are the source of truth:

- <https://github.com/mgorshkov/tinycoder-inference/blob/main/benchmarks/gpu/BENCHMARKS-2080TI.md>
- <https://github.com/mgorshkov/tinycoder-inference/blob/main/benchmarks/gpu/BENCHMARKS-3090.md>
- the 4090/5090 files were added on the engine's Ada/Blackwell branch; the site links the
  [`benchmarks/gpu/` directory](https://github.com/mgorshkov/tinycoder-inference/tree/main/benchmarks/gpu)
  until those files land on `main`, then switch the card-page links to the files.

Before adding a **published** row to a page: run `scripts/text_gate.sh` on the checkpoint, confirm the binary
carries the card's native cubin, run three interleaved runs with the baseline, and check implied GB/s and
TFLOPS against the card's measured roofs. A row that fails a gate is not published. A **reported** row may be
tabulated only when the card and protocol are known, labelled reported with its missing gates named, and never
given a Published badge.

## Editing

- **Static only.** No build step, no bundler, no JavaScript framework, no CDN fonts, analytics or remote
  scripts. Content must be visible without script execution.
- **One stylesheet.** Shared styles live in `assets/site.css`; page-specific additions belong there too, not
  in inline `<style>` blocks.
- **Adding a nav item or page:** update every page's desktop nav, every page's mobile `<details>` menu, the
  footer, and the table above. Flat filenames keep the relative links simple and `file://`-friendly.
- **Adding a card page:** copy `bench-4090.html`, update the title/description/page-head/specs/rules/receipt
  architecture, add a `bench-card` tile to `benchmarks.html` (and optionally the home page), and add the
  footer link if it should be promoted.
- **Adding a benchmark table:** reuse the existing `table.bench` markup and the `.win` / `.base` classes for
  the winner. The 2080 Ti table is generated from the engine markdown table; keep the same column order
  (model, baseline, pp512 TinyCoder/baseline, tg128 TinyCoder/baseline).
- **No claim the benchmark pages do not show.** "Faster", "runs on" and "supported" claims come from the
  engine README, the per-card files or the source, not from memory.
- **No self-link.** The site links the engine, the OpenAI gateway and the VS Code extension; it does not
  advertise its own repository.

## External links

Every outbound link points at one of the product repositories, the issue that documents the 1.0.8 GPU fix,
or a benchmark/model URL already cited by the engine's per-card files. Re-check a link before changing it:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  https://raw.githubusercontent.com/mgorshkov/tinycoder-inference/main/benchmarks/gpu/BENCHMARKS-2080TI.md
```

A `200` means the target exists; a `404` means the path moved or the branch has not reached `main` yet.

## Constraints

- Light and dark themes (light is the default), real headings, alt text on images, visible focus styles and
  a skip link. Keep the contrast of the palette in both themes.
- No analytics, no trackers, no remote images. The site works offline.
- MIT — see [LICENSE](LICENSE) for the canonical text and [`LICENSE.html`](LICENSE.html) for the page the
  site serves.
