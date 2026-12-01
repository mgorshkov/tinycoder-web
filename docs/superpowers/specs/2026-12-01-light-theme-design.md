# Light theme, light by default, switch in the top-right corner

Date: 2026-12-01
Status: implemented 2026-12-01 (amended after review — see Post-review amendments)

## Intent and why

The site is dark-only: colour tokens in `assets/site.css`, plus `color-scheme: dark` in the
stylesheet and a `<meta name="color-scheme" content="dark">` in all eleven pages. The request is a
white theme, shown by default, with a switch in the top-right corner so a reader can get the dark
look back.

The switch must be found where the request says: the top-right of every page. The choice must
survive moving between pages, otherwise an eleven-page site resets a reader's decision on every
click.

## Goals

- Every page opens in the light theme, whatever the operating system prefers.
- One control in the top-right of the nav toggles dark; it is keyboard reachable and announced to
  assistive technology.
- The choice persists across pages and reloads.
- With JavaScript disabled the switch still works for the page in view (it just does not remember).
- A returning dark reader sees no flash of light theme before the stylesheet paints.
- The dark theme looks exactly as it does today.
- Both themes keep the contrast the README promises (AA for body text, 3:1 for UI edges).

## Non-goals

- Following `prefers-color-scheme` automatically.
- A separate theme stylesheet, a build step, a framework, or any new network request.
- Changing layout, typography, copy, or the benchmark pages' content.

## Anti-goals

- Adding JavaScript for anything other than the theme switch.
- A control that cannot be reached by keyboard or named to a screen reader.
- Leaving theme literals scattered through the stylesheet so a new component breaks one theme.
- A switch that looks alive but does nothing when scripts are off.

## Constraints

- Eleven pages duplicate the nav and the footer, so the control's markup is repeated eleven times
  and must stay identical.
- The nav at 390px is already tight (the GitHub label is hidden below 640px); the control has to fit
  without wrapping.
- The site claims: static, offline, no trackers, no external requests.
- Committed design lives in `docs/superpowers/specs/`, per this repo's process.

## Approaches considered

**A — CSS only, no memory.** A real checkbox in the nav; the dark theme applies through
`html:has(#theme-toggle:checked)`. Zero JavaScript, keeps the README's claim literally true. Cost:
every navigation resets to light, which on a multi-page site reads as a broken switch.

**B — CSS-only toggle plus ~15 lines of inline JS for memory (chosen).** The checkbox remains the
mechanism, so it degrades to A when scripts are off. The inline script restores the stored choice
before first paint (no flash) and saves it on change. Cost: the README's "no JavaScript" line becomes
"no JavaScript except one inline theme script"; no network request is added.

**C — light by default, dark only when the OS asks.** No control at all. Rejected: the request names
a switch.

B is chosen: persistence is what makes a switch on a eleven-page site feel finished, and the inline
script is the smallest thing that buys it while keeping A as the no-script behaviour.

## How it works

1. `<html data-theme="dark">` marks dark; the attribute is absent for light, so light is the default
   with no markup.
2. `assets/site.css` holds the light tokens in `:root` and the dark overrides under

   ```css
   html:is([data-theme="dark"], :has(#theme-toggle:checked)) { ... }
   ```

   The `:has()` argument is the no-JavaScript path: the checkbox alone switches the theme. `:is()` is
   forgiving, so a browser without `:has()` drops that argument and keeps the `data-theme` path.
3. Two inline `<script>` blocks:
   - one in `<head>`, after the `color-scheme` meta and before the stylesheet link: read
     `localStorage["tc-theme"]`; if `"dark"`, set `data-theme="dark"` (wrapped in `try/catch`, because
     storage can throw in private modes). It runs before the parser reaches the nav, so a dark reader
     never sees light;
   - one immediately after the switch markup: sync `checked` from `data-theme` and attach the `change`
     listener that sets/removes the attribute and writes `tc-theme`. Running at parse time leaves no
     window where the page is dark but the switch shows light, and no click can be reverted by a later
     sync.
4. `<meta name="color-scheme" content="light dark">` on every page; CSS sets `color-scheme: light` in
   `:root` and `color-scheme: dark` in the dark block, so scrollbars and form controls follow.

## The control

Markup, repeated as the last child of `nav .wrap`, after the GitHub link:

```html
<span class="theme">
  <input class="theme-toggle" type="checkbox" id="theme-toggle" role="switch" aria-label="Dark theme">
  <label class="theme-switch" for="theme-toggle" aria-hidden="true">
    <span class="knob">
      <svg class="theme-icon sun" viewBox="0 0 24 24" aria-hidden="true">…</svg>
      <svg class="theme-icon moon" viewBox="0 0 24 24" aria-hidden="true">…</svg>
    </span>
  </label>
</span>
```

- A 44×24 pill with sun and moon marks and an 18px knob; checked slides the knob and the pill takes
  the dark accents. At 640px and below it shrinks to 40×22 and the nav gap drops to 12px so the row
  still fits 390px.
- The input is visually hidden but focusable; `:focus-visible` on it draws the existing focus ring on
  the label, because the global focus rule only covers `button` and `[tabindex]`.
- `role="switch"` + `aria-label="Dark theme"` means the state is announced (on/off), and the label's
  decorations are `aria-hidden`, so nothing is read twice.

## Palette

The light theme keeps the site's design language: white page, cool near-white panels, dark navy text,
and the teal/blue/purple family darkened until it passes AA on white. Measured on `#ffffff` and on the
panel colour `#f5f7fb`:

| Token | Light value | on white | on panel | Used for |
|---|---|---|---|---|
| `--bg-0` | `#ffffff` | — | — | page |
| `--bg-1` | `#f7f9fd` | — | — | background gradient top |
| `--panel` | `#f5f7fb` | — | — | cards, tiles, pills |
| `--panel-border` | `#dfe4ef` | — | — | hairlines |
| `--text-0` | `#0b1020` | 18.9 | 17.7 | headings, body |
| `--text-1` | `#3f4964` | 8.9 | 8.3 | secondary text |
| `--text-2` | `#5a6480` | 5.9 | 5.5 | meta text |
| `--accent` | `#0f7a6a` | 5.2 | 4.9 | kickers, links, wins |
| `--accent-2` | `#b45309` | 5.0 | 4.7 | kickers, warnings |
| `--blue` | `#2f5fd0` | 5.7 | 5.3 | links, tags |
| `--purple` | `#6b3fd4` | 6.4 | 6.0 | version badges |
| `--code-bg` | `#f3f5fa` | — | — | code blocks |
| `--code-fg` | `#1d2440` | 12.6 | 11.8 | code text |
| `--nav-bg` | `rgba(255,255,255,0.82)` | — | — | sticky nav |

Dark stays frozen: every dark token keeps today's literal (`#05060f`, `#0a0d1e`, `rgba(255,255,255,0.04)`,
…) so the existing look does not drift.

To stop a new component from breaking one theme, the ~35 ad-hoc literals become a small set of
semantic tokens and `color-mix()` tints:

- surfaces: `--surface-2`, `--surface-3`, `--surface-inset` (the `rgba(5,6,15,0.45)` inset tiles);
- edges: `--panel-border`, `--hairline`;
- elevation: `--shadow-1`, `--shadow-2` (today's black alphas become a navy alpha in light);
- inverted surfaces: `--solid-bg` / `--solid-fg` (the white CTA button, which must invert on white);
- hover text: `--hover-text` (today's `#fff` in `.text-link:hover`, `.page-next a:hover`, `.gh-link:hover`);
- code: `--code-bg`, `--code-fg`, `--code-inline-bg`, `--code-inline-fg`, `--code-string` (comments use
  `--text-2`, keywords `--accent`);
- chrome: `--nav-bg`, `--menu-bg`, `--selection-bg`, `--selection-fg`;
- atmosphere: `--glow-a`, `--glow-b`, `--glow-c`, `--grid-line` for `.bg`, `.aurora`, `.grid-overlay`;
- tints: `color-mix(in srgb, var(--accent) 10%, transparent)` and siblings replace the hand-written
  `rgba(56,242,210,…)`, `rgba(91,140,255,…)`, `rgba(177,140,255,…)`, `rgba(255,138,61,…)` fills and
  borders, so every badge, tag, callout and status pill follows the active theme. With the dark
  accent value the mix is byte-for-byte the same colour today's literals produce.

## Files

- `assets/site.css` — light tokens, dark block, tokenised literals, switch styles, mobile guard,
  focus rule.
- All eleven `*.html` — `color-scheme` meta, head script, switch markup in the nav.
- `README.md` — a "Themes" paragraph; the "no JavaScript" claim reworded honestly.
- `docs/superpowers/specs/2026-12-01-light-theme-design.md` — this document.

## Verification

1. Publish-set simulation (root `*.html` + `assets/` + `media/`): every local reference resolves.
2. Static checks: the switch markup and the script appear exactly once on each of the eleven pages;
   no `content="dark"` or `color-scheme: dark` left outside the dark token block; no themeable
   literal left outside the token definitions.
3. Contrast script over the token pairs above: body text ≥ 4.5:1, UI edges ≥ 3:1, in both themes.
4. Serve the published copy and fetch `/` and one sub-page: 200.
5. Manual, by you: both themes on desktop and at 390px, keyboard tab to the switch, and with
   JavaScript disabled the switch still flips the page.

## Decisions made here (yours to overrule)

- Icon-only pill, no visible "Dark"/"Light" text; `aria-label="Dark theme"`.
- No OS auto-detection; light until the reader chooses dark.
- Dark theme frozen to today's values.
- Storage key `tc-theme`, values `light` / `dark`.
- The switch is a native checkbox, not a button, so it survives with scripts off.

## Left to the builder

- Exact glow alphas for `.aurora` and `.bg` on white; the values above are a starting point and must
  be eyeballed for "white, not washed-out grey".
- Whether the pill is 44×24 at all widths or 40×22 below 640px.

## Post-review amendments (shipped)

The review pass changed four things from the text above; the code is the authority:

- The dark rule is `html:is([data-theme="dark"], :has(#theme-toggle:checked))`. `:is()` is forgiving, so the
  `data-theme` path survives browsers without `:has()` (Chrome < 105, Firefox < 121, Safari < 15.4), where a
  plain selector list would have invalidated both.
- Chips that carry text or icons paint `color-mix(..., var(--chip-base))`, with `--chip-base` `transparent`
  in dark and `#ffffff` in light. That keeps them opaque over the hero glow without moving a dark pixel.
- `--hairline-elevated` (0.08), `--switch-icon` and a 1px knob ring keep the stat borders at their original
  dark alpha and the switch thumb at 3:1 or better.
- A `@media (max-width: 360px)` guard trims the nav so the switch is not clipped at 320–360px.
