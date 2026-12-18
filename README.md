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
| `index.html` | Home: the short pitch, what is new in 1.0.13, engine highlights, benchmark card links, Community &amp; Support, CTA. |
| `models.html` | Every model family, the two checkpoint formats, and the exact files behind the published benchmark rows. |
| `cards.html` | Every GPU the engine builds for and what has been measured on each, with a link to each card page. |
| `engine.html` | The engine deep dive: kernels, cuBLAS, formats, model families, native GPU support, EXL3, the VS Code embedding. |
| `api.html` | Embedding `tinycoder_core` and the OpenAI-compatible TinyCoder OpenAI gateway. |
| `quickstart.html` | Build (one-shot and CMake), GPU support, run commands, formats and the fail-loud GPU behaviour. |
| `whats-new.html` | The 1.0.13 release: speculative decoding, the Bonsai/Nemotron 3090 rows and the user-reported 5060 Qwen4 row; plus the 1.0.11/1.0.12 changes and a between-the-tags article. |
| `benchmarks.html` | Benchmark hub: twelve cards in consumer and datacenter groups, the measurement method and the publication rules. |
| `bench-2080ti.html` | The published RTX 2080 Ti table, 15 configurations — four re-measured with speculative decoding — with the llama.cpp / Prism / exllamav3 baselines. |
| `bench-3090.html` | The RTX 3090 table: the 2026-12-14 reporter session, the re-measured Bonsai rows, the Nemotron-3.5-Bolt decode-graph row and the 2026-12-04 Inkling row, **published** with every session disclosed on the page. |
| `bench-4090.html` | Ada (sm_89) specifications and publication rules; **no numbers until the first published session**. |
| `bench-5090.html` | Blackwell (sm_120) specifications, the issue-16 context, publication rules, and **two reported rows, not published**. |
| `bench-5060.html` | RTX 5060 (8 GB): the card as measured, publication rules, **four reported rows from one session plus a user-reported Qwen4-35B-A3B row, none published** — no session baseline, one failing unit test. |
| `bench-t4.html` | T4 (sm_75) specifications, publication rules and receipt; **no rows** until a session on the card. |
| `bench-a100.html` | A100 / A800 / A30 (sm_80) template, with the MIG caveat; **no rows**. |
| `bench-ampere-pro.html` | A10 / A10G / A16 / A2 / A40 (sm_86) template; **no rows**. |
| `bench-l40s.html` | L40S / L40 / L20 / L4 (sm_89) template; **no rows**. |
| `bench-h100.html` | H100 / H200 / H800 / H20 / GH200 (sm_90) template; **no rows**. |
| `bench-b200.html` | B100 / B200 / GB200 (sm_100) template; **no rows**. |
| `bench-b300.html` | B300 / GB300 (sm_103) template; **no rows**. |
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
- **RTX 3090** — the §1 table from `BENCHMARKS-3090.md`, **published**, measured on a rented stand with the
  stand disclosed and the between-session spread kept visible. Most rows are the 2026-12-04 locked-clock
  session; GigaChat3.1, Nemotron-3.5-Bolt and Qwen4-35B-A3B come from later 3090 reporter sessions and are
  named as such on the page. The engine's per-card index lists the file as published.
- **RTX 4090** — card specifications, the publication rules and the receipt command, with **no rows**. The
  page stays empty until a session on that card passes the text gate, checks the native cubin and clears the
  physics check. Do not add estimates.
- **Datacenter and pro** — T4, A100, A10/A40, L40S, H100, B200 and B300. Seven template pages in the same
  shape as the 4090: the card's spec grid from its engine file, the six rules, `scripts/gpu_receipt.sh <arch>`,
  and a link to the per-card file. No rows until a session on that card. "Receipt pending" in the
  `engine.html` matrix means compiled and unit-tested, never measured.
- **RTX 5090** — the same specification and rules page, plus **two reported rows** from a 2026-12-02
  contributor session (Ornith-1.5-9B and Qwen3.8-27B EXL3). They are explicitly **reported, not published**:
  no baseline was measured, and the missing clocks, measured roof and explicit self-test are named on the
  page. The remaining rows stay empty until a published session.
- **RTX 5060 (8 GB)** — the same specification and rules page, plus **four reported rows** from a
  2026-12-13 session (three full offload, one hybrid) and a **user-reported Qwen4-35B-A3B row** with the
  reporting user’s own llama.cpp baseline. They are explicitly **reported, not published**: no
  baseline was measured on the card, the Bonsai decode path has no probe, and one unit test fails there.
  The page was measured with 16 threads, not the reference 36, and says so.

The per-card files in the engine repository are the source of truth — one file per card page, linked from
the bottom of each page:

- <https://github.com/mgorshkov/tinycoder-inference/tree/main/benchmarks/gpu> — indexed by
  [`benchmarks/gpu/README.md`](https://github.com/mgorshkov/tinycoder-inference/blob/main/benchmarks/gpu/README.md),
  which also names Rubin as build-ready, while the engine README's GPU table carries the other page-less parts
  (RTX PRO 6000, GB10, Orin) and the unsupported ones (V100, Pascal).

Before adding a **published** row to a page: run `scripts/text_gate.sh` on the checkpoint, confirm the binary
carries the card's native cubin (the receipt's `cuobjdump` check), run three interleaved runs with the
baseline, and check implied GB/s and TFLOPS against the card's measured roofs. `scripts/gpu_receipt.sh <arch>`
does all of that and writes the artefacts; `tinycoder_bench --print-caps` is the one-line device summary. A row that fails a gate is not published. A **reported** row may be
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
- **Community links.** The two Telegram channels (`t.me/tinycoder_news`, `t.me/tinycoder_support`) live in every
  footer, in a Community & support section at the bottom of every page except the license, and the home page
  carries the full section; both are labelled as Russian-speaking. Keep the copies identical on every page
  when adding one.

## External links

Every outbound link points at one of the product repositories, the issue that documents the 1.0.8 GPU fix, the
project's two Telegram groups, or a benchmark/model URL already cited by the engine's per-card files. Re-check
a link before changing it:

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
