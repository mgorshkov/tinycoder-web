# Footer mark: use the colour tile

Date: 2026-12-01
Status: approved 2026-12-01

## Intent and why

The footer brand mark is the black `media/icon.svg` at 26px. On the dark theme it is almost invisible
(black on `#05060f`), and on the light theme it is a flat monochrome glyph next to a full-colour nav mark.
Use the colour app tile that the nav already shows at 38px (`media/tinycoder.jpg`), so the brand is the
same object at every size.

## Goals

- Every page's footer shows the colour tile at the size and alignment it already has.
- The change is invisible to layout: same 26×26 box, same 7px radius, same `object-fit: cover`, same
  flex baseline with the wordmark.
- The black SVG remains the favicon; nothing else changes.

## Non-goals

- No nav change, no hero logo, no new asset, no stylesheet change.
- No touch to the favicon or apple-touch-icon.
- No copy change.

## Anti-goals

- A footer mark that is a different size or radius from the nav's, so the two look unrelated.
- Introducing a caption or alt text that repeats the wordmark beside it.

## Constraints

- Eleven pages carry an identical footer; the `<img>` line is byte-identical in all of them.
- Static site: no build step, no new request, the file is already in `media/`.
- `media/tinycoder.jpg` is 1254×1254 with its rounded corners and navy field baked in.

## Approaches considered

- **Footer swap (chosen).** One asset substitution in eleven footers. Fixes the one place the mark reads as
  broken, at zero layout risk.
- **Home hero restore.** A 96–124px centred tile above the `<h1>`, as the pre-split page had. Stronger brand
  presence, but it was removed on purpose in the multipage split and it changes the home page's first screen.
- **Both.** The hero work above, plus the footer.

The footer swap is chosen because it fixes a real defect (an invisible mark) rather than re-opening a
decision the split already made.

## The change

In every `*.html`, the footer block

```html
<img src="media/icon.svg" alt="" width="26" height="26">
```

becomes

```html
<img src="media/tinycoder.jpg" alt="" width="26" height="26">
```

`alt=""` stays: the mark is decorative and the wordmark next to it already names the brand. The nav's
optional `decoding="async"` is not needed at 26px and is not added.

## Verification

1. A markup check over all eleven pages: exactly one footer `<img>` and its `src` is `media/tinycoder.jpg`.
2. The publish-set link check still resolves every local reference.
3. The published copy serves 200 for `/` and one sub-page.
4. Diff review: eleven one-line changes, no stylesheet or script change.

## Left to the builder

Whether the tile reads well at 26px on the dark theme — it is the nav's own asset, so the answer is
already visible in the nav; the human partner confirms it in the footer.
