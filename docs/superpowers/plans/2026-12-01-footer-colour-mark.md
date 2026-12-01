# Footer Colour Mark Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (recommended) to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every page's footer shows the colour TinyCoder tile instead of the almost-invisible black SVG, at the same 26px size and alignment.

**Architecture:** Eleven identical one-line `<img src>` substitutions in the footers. No stylesheet, script, or layout change; the asset already ships in `media/`.

**Tech Stack:** Plain HTML. No build step, no new request.

**Spec:** [`docs/superpowers/specs/2026-12-01-footer-colour-mark-design.md`](../specs/2026-12-01-footer-colour-mark-design.md)

## Global Constraints

- Eleven pages: `index.html`, `engine.html`, `api.html`, `benchmarks.html`, `bench-2080ti.html`, `bench-3090.html`, `bench-4090.html`, `bench-5090.html`, `whats-new.html`, `quickstart.html`, `LICENSE.html`.
- The footer `<img>` keeps `alt="" width="26" height="26"`; only `src` changes, from `media/icon.svg` to `media/tinycoder.jpg`.
- No CSS change: `.foot-logo img` already sets 26×26, 7px radius and `object-fit: cover`.
- `media/icon.svg` stays as the favicon; do not delete or rename anything in `media/`.
- No new files, no new network requests, no copy change.

## Review Focus

- **A page missed:** a footer that still points at the black SVG. Pinned by the markup check in Task 1.
- **A page with two marks:** a duplicated `<img>` after the edit. Pinned by the per-page count check.
- **The favicon regression:** `icon.svg` removed from `<head>` instead of only from the footer. Pinned by the head check.
- **A layout shift:** width/height/radius changed, so the footer wordmark moves. Pinned by the attribute check.
- **A broken path:** the JPG name misspelled, so the mark 404s. Pinned by the publish-set link check.

---

### Task 1: Swap the footer mark

**Files:**
- Modify: all eleven `*.html` (footer block only)
- Create (scratch, never committed): `.check/mark.mjs`

**Interfaces:**
- Consumes: `media/tinycoder.jpg` (already used by the nav).
- Produces: nothing other tasks consume.

- [ ] **Step 1: Write the failing check**

`.check/mark.mjs` (Node, no deps), four checks:

```js
// footer-mark: each page's footer has exactly one <img> and its src is "media/tinycoder.jpg"
// footer-unchanged: that img still carries alt="" width="26" height="26"
// favicon-kept: each <head> still has href="media/icon.svg"
// publish-links: root *.html + assets/ + media/ copied to .check/site, every relative href/src resolves
```

Run: `node .check/mark.mjs`

Expected: FAIL on `footer-mark` (11/11 pages still point at `media/icon.svg`); the other three PASS.

- [ ] **Step 2: Swap the footer image on all eleven pages**

In each page's `<footer>`, change

```html
<img src="media/icon.svg" alt="" width="26" height="26">
```

to

```html
<img src="media/tinycoder.jpg" alt="" width="26" height="26">
```

Only the footer occurrence changes; the `<head>` favicon link keeps `media/icon.svg`.

- [ ] **Step 3: Run the check**

Run: `node .check/mark.mjs`

Expected: all four PASS.

- [ ] **Step 4: Serve the published copy**

Run: `python3 -m http.server 8134` from `.check/site`, then
`curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:8134/ http://127.0.0.1:8134/engine.html`

Expected: `200 text/html` twice. Stop the server.

- [ ] **Step 5: Review the diff and commit**

Run: `git diff --stat` — expect eleven files, one changed line each, plus the new design doc in `docs/`.

```bash
rm -rf .check
git add *.html
git commit -m "Footer: use the colour logo mark on every page"
```

---

## Self-Review

- Spec coverage: the swap (Step 2), the unchanged attributes (Steps 1/3), the favicon (Step 1), the layout
  contract (Global Constraints), verification (Steps 3/4).
- Step scan: each step is one command or one substitution; nothing open.
- Type consistency: the same `src` string and attribute list in the check, the edit and the constraints.
- Review Focus: five failure modes, each pinned to a named check.
- Proportion: one task, five steps; the plan is shorter than the diff review it triggers.

## Handoff

One task, one line repeated. Recommended: **Native** — a reviewer per task would cost more than the change.
