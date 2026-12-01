# Light Theme + Top-Right Switch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a light theme that every page opens in by default, with a keyboard-accessible switch in the top-right of the nav that remembers the reader's dark choice.

**Architecture:** Light colour values live in `:root`; dark values move into one override block selected by `html:is([data-theme="dark"], :has(#theme-toggle:checked))` — forgiving, so the attribute path survives where `:has()` is unsupported. A native checkbox is the switch, so it works with scripts off; two short inline scripts (one pre-paint in `<head>`, one wiring the control) restore and save a `localStorage` choice.

**Tech Stack:** Plain HTML, one shared CSS file, two short inline scripts. No build step, no framework, no new requests.

**Spec:** [`docs/superpowers/specs/2026-12-01-light-theme-design.md`](../specs/2026-12-01-light-theme-design.md)

## Global Constraints

- Eleven pages carry the nav: `index.html`, `engine.html`, `api.html`, `benchmarks.html`, `bench-2080ti.html`, `bench-3090.html`, `bench-4090.html`, `bench-5090.html`, `whats-new.html`, `quickstart.html`, `LICENSE.html`.
- Storage key `tc-theme`, values `"dark"` / `"light"`; absent means light.
- Dark is carried by `<html data-theme="dark">`; light is the attribute's absence.
- `<meta name="color-scheme" content="light dark">` on all eleven pages.
- The switch is `#theme-toggle`, `role="switch"`, `aria-label="Dark theme"`, placed as the last child of `nav .wrap`, after `a.gh-link`.
- The inline script sits after the `color-scheme` meta and **before** the `assets/site.css` link.
- The dark theme keeps today's values; a token may absorb literals that differ by at most 0.01 alpha, and that is the only permitted dark drift.
- Light text on `#ffffff` and `#f5f7fb` must be ≥ 4.5:1; the switch boundary ≥ 3:1.
- No new network requests, no external fonts, no build step, no new pages.
- 390px nav must not wrap.

## Review Focus

- **Dark reader with a stored choice loads a page:** they must not see the light theme first. Pinned by Task 2, check `script-before-css`.
- **A literal left untokenized in one theme:** white hover text on white, or a dark code panel in the light theme. Pinned by Task 1, check `no-themeable-literals`.
- **Scripts disabled:** the switch still flips the page, because the checkbox drives `:has()`. Pinned by Task 2, check `has-selector-pair`, and the manual pass.
- **Storage unavailable (private mode, storage disabled):** the page must still render and toggle, because both `localStorage` accesses are guarded. Pinned by Task 2, check `storage-guarded`.
- **Switch at 390px:** the nav row must not wrap or push the control off-screen. Pinned by Task 2, check `mobile-guard`, and the manual pass.
- **Nav drift:** eleven copies of the markup must stay identical. Pinned by Task 2, check `switch-identical`.

---

### Task 1: Tokenize the palette with no visual change

**Files:**
- Modify: `assets/site.css` (all 901 lines; themeable literals only)
- Create (scratch, never committed): `.check/site.mjs`

**Interfaces:**
- Produces: the token names below, consumed by Task 2's light block. Dark values in this task are today's literals.
- Produces: `.check/site.mjs` with checks `no-themeable-literals` and `dark-values-frozen`, run as `node .check/site.mjs`.

Token contract (name → dark value):

| Token | Dark value (today's literal) |
|---|---|
| `--bg-0`, `--bg-1`, `--bg-2` | `#05060f`, `#0a0d1e`, `#11152e` |
| `--panel`, `--panel-border` | `rgba(255, 255, 255, 0.04)`, `rgba(255, 255, 255, 0.09)` |
| `--text-0`, `--text-1`, `--text-2` | `#f2f5ff`, `#aeb6d4`, `#8b93b5` |
| `--accent`, `--accent-2`, `--blue`, `--purple` | `#38f2d2`, `#ff8a3d`, `#5b8cff`, `#b18cff` |
| `--surface-2`, `--surface-3` | `rgba(255,255,255,0.05)`, `rgba(255,255,255,0.02)` |
| `--surface-inset` | `rgba(5, 6, 15, 0.45)` |
| `--hairline`, `--hairline-strong` | `rgba(255,255,255,0.06)`, `rgba(255,255,255,0.14)` |
| `--shadow-1`, `--shadow-2` | `rgba(0,0,0,0.35)`, `rgba(0,0,0,0.55)` |
| `--solid-bg`, `--solid-fg` | `#ffffff`, `#0b0d1a` |
| `--hover-text` | `#ffffff` |
| `--code-bg`, `--code-fg` | `#070a18`, `#d7ddff` |
| `--code-inline-bg`, `--code-inline-fg` | `rgba(255,255,255,0.06)`, `#cfe4ff` |
| `--code-string` | `#ffc98a` |
| `--nav-bg`, `--menu-bg` | `rgba(5, 6, 15, 0.62)`, `#0b0f22` |
| `--selection-bg`, `--selection-fg` | `rgba(56,242,210,0.28)`, `#ffffff` |
| `--glow-a`, `--glow-b`, `--glow-c` | `rgba(56,242,210,0.12)`, `rgba(91,140,255,0.14)`, `rgba(177,140,255,0.10)` |
| `--aurora-a`, `--aurora-b` | `rgba(56,242,210,0.16)`, `rgba(91,140,255,0.18)` |
| `--grid-line` | `rgba(255,255,255,0.035)` |

Two literals are deliberately **not** tokenized: the `#000` stops in the two mask gradients (they are alpha masks, not colour) and the `#05060f` inside `.skip-link`, which becomes `var(--solid-fg)`.

- [ ] **Step 1: Write the failing check**

`.check/site.mjs` (ESM, Node, no deps). First two checks:

```js
// no-themeable-literals: fail on colour literals outside the :root token block.
// Scans assets/site.css; allowed remainders are only:
//   #000 inside mask-image/-webkit-mask-image, and hex/rgba inside the :root block itself.
// dark-values-frozen: parse :root and assert each token equals the table value above.
```

Run: `node .check/site.mjs`

Expected: FAIL listing roughly 30 hits — e.g. `assets/site.css:90` (`#000` mask, allowed), `assets/site.css:187` (`color: #fff`), `assets/site.css:352` (`box-shadow: 0 24px 48px rgba(0,0,0,.4)`).

- [ ] **Step 2: Define the tokens and replace every themeable literal**

Add the table's tokens to `:root`. Apply these role mappings; a token replaces **every** literal in that role:

- `nav` background → `var(--nav-bg)`; `nav-more-panel` background → `var(--menu-bg)`.
- Every `rgba(255,255,255,0.06)`/`0.05`/`0.09` border → `var(--hairline)` or `var(--panel-border)` by thickness role; `0.14`/`0.18` ring and hover borders → `var(--hairline-strong)`.
- Card, bench-card, win-panel and format-card gradients → `linear-gradient(160deg, var(--surface-2), var(--surface-3))`; `.table-scroll` and `.table.bench tr:hover` → `var(--surface-3)`; `thead` → `var(--panel)`.
- `.win-stat` and `.fs` → `var(--surface-inset)`.
- Every black `box-shadow` → `var(--shadow-1)` (cards, bench-cards) or `var(--shadow-2)` (menus, cta) by depth.
- `.code` → `var(--code-bg)`; `.code pre` → `var(--code-fg)`; `.code .s` → `var(--code-string)`; inline `code` background/colour → `var(--code-inline-bg)`/`var(--code-inline-fg)`.
- `.gh-big` background/text → `var(--solid-bg)`/`var(--solid-fg)`; `.btn-primary` text and `.skip-link` text → `var(--solid-fg)`.
- `.gh-link:hover`, `.text-link:hover`, `.page-next a:hover` colour → `var(--hover-text)`.
- `::selection` → `var(--selection-bg)`/`var(--selection-fg)`.
- `.bg` radial stops → `var(--glow-a/b/c)`; `.aurora::before/::after` → `var(--aurora-a/b)`; `.grid-overlay` lines → `var(--grid-line)`.
- Every `rgba(56,242,210,X)` → `color-mix(in srgb, var(--accent) X%, transparent)`; likewise `rgba(91,140,255,X)` → `var(--blue)`, `rgba(177,140,255,X)` → `var(--purple)`, `rgba(255,138,61,X)` → `var(--accent-2)`.
- `#05060f` in `.brand-logo`-adjacent shadows is left to the `--shadow-*`/tint rule; nothing keeps a raw hex.

Run: `node .check/site.mjs`

Expected: PASS both checks.

- [ ] **Step 3: Verify the dark theme is unchanged in structure**

Run: `node .check/site.mjs` — `dark-values-frozen` must report 0 mismatches. Note in the commit that gradients collapsed four near-identical alphas into `--surface-2/3` (≤0.01 delta).

- [ ] **Step 4: Serve and confirm nothing broke**

Run: `python3 -m http.server 8130` from a directory containing root `*.html`, `assets/`, `media/`; then `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8130/index.html`

Expected: `200`. Kill the server afterwards.

- [ ] **Step 5: Commit**

```bash
git add assets/site.css
git commit -m "CSS: tokenize the dark palette, no visual change"
```

---

### Task 2: Light palette, switch, persistence, docs

**Files:**
- Modify: `assets/site.css`
- Modify: all eleven `*.html`
- Modify: `README.md`
- Modify: `.check/site.mjs` (scratch)

**Interfaces:**
- Consumes: Task 1's tokens and `.check/site.mjs`.
- Produces: `html:is([data-theme="dark"], :has(#theme-toggle:checked))` contract, `#theme-toggle`, `tc-theme` storage key.

- [ ] **Step 1: Extend the checker with the failing tests**

Add checks:

- `theme-block-pair`: every token defined in `:root` is also defined in the dark block, and vice versa.
- `contrast`: WCAG ratios from parsed token values — `--text-0/1/2`, `--accent`, `--accent-2`, `--blue`, `--purple` on `--bg-0` and `--panel` ≥ 4.5; `--switch-border` on `--bg-0` and `--panel` ≥ 3.
- `switch-markup`: each of the eleven files has exactly one `id="theme-toggle"`, one `role="switch"`, one `aria-label="Dark theme"`, and the `span.theme` sits after `a.gh-link` inside `nav .wrap`.
- `switch-identical`: the extracted `<span class="theme">…</span>` block is byte-identical across all eleven.
- `script-before-css`: index of the theme `<script>` < index of `assets/site.css` in `<head>`, in all eleven.
- `meta`: `content="light dark"` exactly once per page, and no `data-theme` attribute hardcoded.
- `storage-guarded`: the script text contains `try {` before each `localStorage.` access.
- `forgiving-dark-selector`: the dark block keeps `[data-theme="dark"]` reachable without `:has()` — either
  `html:is([data-theme="dark"], :has(#theme-toggle:checked))`, or a split rule behind `@supports selector(:has(...))`.
  (A plain selector list is a defect: an unsupported selector invalidates the whole list.)
- `mobile-guard`: a `@media (max-width: 640px)` block sets `.theme-switch` width ≤ 40px.
- `publish-links`: build the published set (root `*.html` + `assets/` + `media/`) in `.check/site/`, then assert every relative `href`/`src` resolves.

Run: `node .check/site.mjs`

Expected: FAIL on every new check except `publish-links`.

- [ ] **Step 2: Write the light values and split the blocks**

`:root` becomes the light palette; add one dark block and set `color-scheme` in each:

```css
:root {
  --bg-0:#ffffff; --bg-1:#f7f9fd; --bg-2:#eef2f9;
  --panel:#f5f7fb; --panel-border:#dfe4ef;
  --text-0:#0b1020; --text-1:#3f4964; --text-2:#5a6480;
  --accent:#0f7a6a; --accent-2:#b45309; --blue:#2f5fd0; --purple:#6b3fd4;
  --surface-2:rgba(15,23,42,0.04); --surface-3:rgba(15,23,42,0.015); --surface-inset:rgba(15,23,42,0.04);
  --hairline:rgba(15,23,42,0.08); --hairline-strong:rgba(15,23,42,0.14);
  --shadow-1:rgba(15,23,42,0.08); --shadow-2:rgba(15,23,42,0.16);
  --solid-bg:#0b1020; --solid-fg:#ffffff; --hover-text:#0b1020;
  --code-bg:#f3f5fa; --code-fg:#1d2440; --code-inline-bg:rgba(15,23,42,0.06); --code-inline-fg:#223058; --code-string:#8a4b00;
  --nav-bg:rgba(255,255,255,0.82); --menu-bg:#ffffff;
  --selection-bg:rgba(15,122,106,0.18); --selection-fg:#0b1020;
  --glow-a:rgba(15,122,106,0.10); --glow-b:rgba(47,95,208,0.10); --glow-c:rgba(107,63,212,0.08);
  --aurora-a:rgba(15,122,106,0.14); --aurora-b:rgba(47,95,208,0.12);
  --grid-line:rgba(15,23,42,0.05);
  --switch-border:#7f8899; --switch-track:#eef1f7; --switch-knob:#ffffff;
  color-scheme: light;
}
html:is([data-theme="dark"], :has(#theme-toggle:checked)) {
  /* Task 1's dark values, unchanged */
  color-scheme: dark;
}
```

- [ ] **Step 3: Add the switch markup to all eleven pages**

Insert immediately after the closing `</a>` of `nav a.gh-link`, inside `nav .wrap`:

```html
<span class="theme">
  <input class="theme-toggle" type="checkbox" id="theme-toggle" role="switch" aria-label="Dark theme">
  <label class="theme-switch" for="theme-toggle" aria-hidden="true">
    <span class="knob"></span>
  </label>
</span>
```

- [ ] **Step 4: Add the head script before the stylesheet link**

Insert after the `color-scheme` meta and before `<link rel="stylesheet" href="assets/site.css">`, identical in all eleven:

```html
<script>
  (function () {
    var root = document.documentElement, key = "tc-theme", stored = null;
    try { stored = localStorage.getItem(key); } catch (e) {}
    if (stored === "dark") root.setAttribute("data-theme", "dark");
    document.addEventListener("DOMContentLoaded", function () {
      var box = document.getElementById("theme-toggle");
      if (!box) return;
      box.checked = root.getAttribute("data-theme") === "dark";
      box.addEventListener("change", function () {
        if (box.checked) root.setAttribute("data-theme", "dark");
        else root.removeAttribute("data-theme");
        try { localStorage.setItem(key, box.checked ? "dark" : "light"); } catch (e) {}
      });
    });
  })();
</script>
```

- [ ] **Step 5: Switch the meta on all eleven pages**

Change `<meta name="color-scheme" content="dark">` to `content="light dark"`.

- [ ] **Step 6: Style the control**

Add after the `/* ---------- navigation ---------- */` block:

```css
.theme { position: relative; display: inline-flex; align-items: center; }
.theme-toggle { position: absolute; inset: 0 auto auto 0; width: 1px; height: 1px; opacity: 0; }
.theme-switch {
  position: relative; width: 44px; height: 24px; border-radius: 999px;
  display: inline-flex; align-items: center; justify-content: space-between; padding: 0 5px;
  background: var(--switch-track); border: 1px solid var(--switch-border);
  cursor: pointer; transition: background .2s, border-color .2s;
}
.theme-switch .knob {
  position: absolute; top: 2px; left: 2px; width: 18px; height: 18px; border-radius: 50%;
  background: var(--switch-knob); box-shadow: 0 1px 3px var(--shadow-2);
  transition: transform .2s;
}
.theme-toggle:checked + .theme-switch .knob { transform: translateX(20px); }
.theme-toggle:focus-visible + .theme-switch { outline: 2px solid var(--accent); outline-offset: 3px; }
```

and in the existing `@media (max-width: 640px)` block:

```css
nav .wrap { gap: 12px; }
.theme-switch { width: 40px; height: 22px; }
.theme-switch .knob { width: 16px; height: 16px; }
.theme-toggle:checked + .theme-switch .knob { transform: translateX(18px); }
```

- [ ] **Step 7: Run the checks**

Run: `node .check/site.mjs`

Expected: every check PASS; `contrast` prints light pairs (18.93, 8.94, 5.88, 5.23, 5.02, 5.72, 6.39) and dark pairs; `publish-links` reports 0 broken.

- [ ] **Step 8: Serve the published copy and fetch two pages**

Run: `curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:8131/ http://127.0.0.1:8131/engine.html`

Expected: `200 text/html` twice.

- [ ] **Step 9: Document it**

In `README.md`: add a **Themes** paragraph (light default, switch top-right, `data-theme="dark"`, `tc-theme`, the `:has()` fallback), and reword the "no JavaScript" claim in the intro and in **Editing** to say no frameworks and one inline theme script.

- [ ] **Step 10: Clean up and commit**

```bash
rm -rf .check
git status --short   # must list only assets/site.css, the eleven *.html, README.md
git add assets/site.css *.html README.md
git commit -m "Site: light theme by default, dark via a switch in the nav"
```

---

## Self-Review

- Spec coverage: intent/goals → Task 2; mechanism (`data-theme`, `:has`, script ordering, storage) → Task 2 Steps 2/4; control → Steps 3/6; palette and tokenization → Task 1 + Task 2 Step 2; files/README → Step 9; verification list → Steps 1/7/8 + manual pass; non-goals kept (no `prefers-color-scheme`, no build, no new page).
- Step scan: each step names a command or an exact edit; the only judgement left is choosing `--surface-2` vs `--surface-3` for a gradient, fixed by role in Step 2's mapping.
- Type consistency: token names, the `#theme-toggle` id, `tc-theme`, and the two dark selectors are identical across checks, CSS and script.
- Review Focus: each of the six failure modes maps to a named check and a step.
- Proportion: two tasks; the palette table carries values rather than CSS bodies.

## Handoff

Execution method is still open. Recommended: **Native** — the two tasks share one stylesheet and one token contract, and the checker must be extended between them, so splitting across agents would cost more than it saves.

## Deviations shipped (post-review)

- Two `<script>` blocks instead of one: the `<head>` script only sets the pre-paint attribute, and a second
  block immediately after the switch syncs `checked` and attaches the listener, removing the window where
  the page was dark but the switch showed light.
- The switch markup carries sun/moon SVGs inside the knob, and `html[data-theme="dark"]` mirrors drive the
  knob/icon so the control matches the page before scripts wire up.
- `--chip-base`, `--hairline-elevated`, `--shadow-card-hover`, `--shadow-cta`, `--on-solid`, `--switch-icon`
  and `--bg-2` removal were added in the fix passes; see the spec's Post-review amendments.
