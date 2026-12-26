<!--
  Draft. Submit it by hand on the tracker.
  Tracker: Chromium Issue Tracker
  New bug form: https://issues.chromium.org/issues/new
  Product / Component: Blink>Paint (the component of the related corner-shape painting bugs 585390697 and 532163949)
  Fields to set (version, hardware, keywords): Type: Bug; OS: Mac; Found In: 159.0.8154.113, 162.0.8239.0
  New issue wizard: role Web Developer, category API; Operating System: Mac OS; Channel: Stable; Chrome version: 159.0.8154.113; Did this work before: Not applicable
  The wizard limits the summary to 100 characters and each text field to 5000 characters: put "Steps to reproduce" and "Environment" in the steps field, and the other sections in the problem description field.
  See Also: https://issues.chromium.org/issues/532163949
  Attach: repro.html
-->

# corner-shape: squircle on a tall box paints a thick border and hides the overflow: clip content

## Steps to reproduce

1. Open the attached testcase (also available at https://tak-dcxi.github.io/css-browser-bugs/bugs/corner-shape-tall-box-not-painted/repro.html). Keep the page zoom at 100%.
2. The page has two boxes side by side. Both are 200px wide and 20000px tall, with `border: 1px solid black`, `border-radius: 12px`, and `overflow: clip`. The content of each box is a repeating pattern of blue and white stripes.
3. The "Test (squircle)" box also has `corner-shape: squircle`. The "Reference (round)" box does not. This is the only difference between them.
4. Compare the border and the stripes of the two boxes.

## Actual results

In the Test box:

- The border is not 1px wide. In Chrome 159, thick black bands appear along the top, left, and right edges. In Chrome Canary 162, the whole inside of the box is filled with the border color.
- The stripes are not painted, except in a small triangle at the top left corner.

The Reference box is painted correctly.

The failure occurs only in a range of heights (about 16560px to 31800px for this radius and border width). See Environment for the conditions.

## Expected results

The Test box should have a 1px border and blue stripes from top to bottom, like the Reference box. Only the shape of the four corners should differ.

## Specification

CSS Borders and Box Decorations Module Level 4, 3.9.4 Rendering corner-shape:
https://drafts.csswg.org/css-borders-4/#corner-shape-rendering

- "An element’s border is rendered in the area between its outer contour and its inner contour."
- "An element’s overflow area is shaped by its inner contour."

The contours are the box's edges with the four corners cut out, so away from the corners the border should be 1px wide and the content should be visible. The height of the box should only change the length of the straight edges. The one step that uses the size of the box (the coverage in the outset-adjusted border radius) does not affect the result here, because the 12px radius is greater than the outset of -1px.

## Environment

- Chrome 159.0.8154.113, macOS 27.3 (arm64)
- Chrome Canary 162.0.8239.0, macOS 27.3 (arm64)
- Chromium 159.0.8154.6 (bundled with Playwright 1.65.2), macOS 27.3 (arm64)

No settings changed. Results were taken with Playwright and then confirmed by eye in the Chrome and Chrome Canary apps.

The following variations are not in the attached testcase. They were checked in Chrome 159.0.8154.113, with the other conditions the same as in the testcase:

- Height: with the 12px radius, it is correct at 16550px, fails from 16560px to 31800px, and is correct again at 32000px and at the taller heights tried (up to 66000px).
- Radius: the range of failing heights grows with the radius, at roughly 1400 to 2600 times the radius (sampled in steps of 50 times the radius). For example, 7800px to 15900px for a 6px radius, and 10800px to 21200px for 8px. With a 1px border, no failure was found for radii of 5px or less, or for 15px to 20px.
- Shape: only `squircle` and `superellipse(2)` fail. `round`, `square`, `bevel`, `scoop`, `notch`, and the other `superellipse()` values tried (from -0.5 to 4, including 1.9 and 2.1) do not.
- Overflow: `clip`, `hidden`, and `auto` all hide the content. With `visible`, the content is painted, but the thick border bands still appear.
- Border width: with the 12px radius, it fails with 1px to 6px borders and does not fail with no border.
- Position: with the 12px radius, it fails when the left edge of the box is at x = 16px to 40px, and not at 0 to 12px or at 64px or more. The testcase puts the box at x = 20px.
- `will-change: transform` on the box avoids the failure.
- The device scale factor (1 to 3) does not change the range of failing heights.

## Other browsers

- Safari 27.3, Safari Technology Preview 27.0 (22627.1.6.3), and WebKit 27.2 bundled with Playwright: correct.
- Firefox 162.0.2 and Firefox 159.0 (bundled with Playwright): `corner-shape` is not supported.
- Firefox Nightly 163.0a1: `CSS.supports('corner-shape', 'squircle')` is true, but the corner shape has no effect on painting, so it cannot be compared.

## Possible cause

This is a guess; I have not checked the source. The border and the overflow clip both use the inner contour, and both look as if only its top left corner were left. Small changes in the radius, the border width, or the position make the failure appear or disappear, so it may be a numerical precision problem in the path operations. Issue 532163949 (fixed) was a different corner-shape symptom that was described there as a known Skia PathOps issue.

## Web Platform Tests

No test for tall boxes was found, judging from the names of the tests that match `corner-shape`, `superellipse`, and `squircle` on wpt.fyi. The closest ones pass in Chrome (stable 159.0.8154.112 and experimental 162.0.8223.0, 2026-12-18 runs):

- css/css-borders/corner-shape/corner-shape-squircle.html
- css/css-borders/corner-shape/corner-shape-overflow-clip-margin.html
