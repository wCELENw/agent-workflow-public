---
name: browser-verification
description: Verify frontend changes in a real browser, including layout, console errors, responsive states, network failures, screenshots, and interactions. Use after local or deployed web UI changes, visual fixes, forms, navigation, asset updates, canvas or 3D work, or whenever browser verification should replace static guessing.
license: MIT
metadata:
  abvx_status: experimental
  abvx_origin: adapted
  abvx_eval_tier: fixture_checked
---

# Browser Verification

Trust the browser, not static guesses. Use real rendering for frontend claims.

## Setup

Prefer the repo's existing Playwright setup. If none exists, install browser tooling in a local tool directory or temporary environment rather than adding a production dependency.

Use a local static or dev server when file URLs would not match production behavior.

For security review of live targets, request routing through `authorized-security-router` first so scope, allowed actions, and non-destructive boundaries are explicit.

## Verification Loop

1. Start the app or static server.
2. Open the target URL in a browser-controlled session.
3. Check console errors and failed network requests.
4. Verify key selectors render and have nonzero bounding boxes.
5. Verify images/assets are complete and natural dimensions are nonzero.
6. Check desktop and mobile viewports.
7. Check horizontal overflow: `document.documentElement.scrollWidth <= innerWidth + 1`.
8. Exercise the primary interaction path.
9. Capture screenshots only when useful for review or debugging.
10. Stop local servers before finalizing.

## Common Assertions

- page loaded with expected title or heading;
- no failed requests for CSS, JS, images, fonts, or data;
- no severe console errors;
- target controls are visible and enabled;
- form submission or navigation reaches expected state;
- responsive layout has no text overlap or horizontal scroll;
- animated/canvas/3D surfaces have nonblank rendered pixels when relevant.

## Guardrails

- Do not commit local Playwright tooling unless the repo already owns browser tests.
- **Visible is not usable.** An overlay (modal veil, tooltip layer, z-index stacking) can paint over a control that still screenshots perfectly. Before calling a form interactive, check `document.elementFromPoint` at the control's centre returns the control or its descendant, then send a real click/typing sequence and assert focus and the changed value — an element that receives no focus passes silently because nothing throws. A screenshot proves layout only, never hit-testing.
- If browser install fails, report the fallback checks honestly.
- For authenticated or paid flows, avoid real side effects unless explicitly approved.

## Viewport emulation over CDP

Screenshotting a responsive page through CDP needs the device-metrics call, and the `mobile` flag quietly changes what you measure:

- Set `Emulation.setDeviceMetricsOverride(width, height, deviceScaleFactor=1, mobile=False)` for CSS-pixel viewports. With `mobile=True` the layout viewport is inflated (asking for 390×844 yielded `innerHeight` 2121 and a "full height" element at 2089 px), so `100dvh` sheets look short, media queries still match but heights are nonsense, and your `getBoundingClientRect` numbers are meaningless.
- Assert `innerHeight`/`innerWidth` equal the requested size right after navigation; if they differ, the override did not take — reload with `Page.reload ignoreCache=True` before measuring or shooting.
- Keep `deviceScaleFactor=1` for full-page shapes; at 2 a page taller than the viewport comes back as a tiled collage and reads as broken layout.
- Measure the zones you are about to judge (`head`, `body`, `footer` heights as a share of the sheet) and quote them; "looks compact" is not evidence when the complaint was that the header eats the screen.

## Background tabs and off-screen elements

- A page that gates its polling on `document.hidden` does nothing in a background or headless tab:
  the grid stays on a loading state and the UI looks broken while the code is fine. Fetch the data
  inside the page context, call the page's own global render function (top-level `function`
  declarations in a classic `<script>` are global), then assert the rendered DOM instead of the
  polling path.
- `window.scrollTo` does not move a page whose content scrolls an inner container, so an element
  can stay below the screenshot even after `scrollIntoView`. Capture that element by its own rect
  with CDP `Page.captureScreenshot(captureBeyondViewport=True, clip={x, y, width, height, scale})`,
  using `rect.left + scrollX` and `rect.top + scrollY`.
- Selector guesses lose to the mount code: when a chart's areas or lines are missing from a
  query, dump every node with its class/fill/stroke before concluding the render failed — the
  class name in the source is the contract, not the one you expected.

## Rendering a screenshot fixture

When a PNG is the artefact itself — a control image a model must read, a visual baseline, a page handed to
someone — render it from the page with headless Chrome and treat the file's size as a checked fact, not a hint:

```
"C:/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=420,352 \
  --screenshot=C:\\abs\\path\\out.png file:///C:/abs/path/page.html
```

- **Pass an absolute native path to `--screenshot`.** A bare filename launched from git-bash is written
  somewhere else, and the command still reports «N bytes written». Read the file you meant to write.
- **Size the window to the content, not to the default.** A window narrower than the page silently clips
  the right edge: the render looks normal, the last digits of every right-aligned number disappear, and a
  fixture that is the acceptance etalon then makes a correct reader look wrong. Compute the width from the
  page's own box (`width` + horizontal padding + margins) and assert the result: pixels = CSS size ×
  device-scale-factor.
- **Look at the result before shipping it.** Read the PNG once and check the edge columns and the smallest
  text — a cropped baseline costs a whole review round later, blamed on whoever read the image.
- If the bundled Playwright headless shell is absent, the installed Chrome with `--headless=new` renders the
  same page; note which instrument produced the file.

## Final Report

Include URLs, viewports, checks run, commands, failures found, and whether screenshots were captured.
