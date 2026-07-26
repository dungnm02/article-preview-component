# Frontend Mentor - Article preview component solution

This is a solution to the [Article preview component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/article-preview-component-dYBN_pYFT).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Known deviations from the design](#known-deviations-from-the-design)
  - [Accessibility notes](#accessibility-notes)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See the social media share links when they click the share icon

### Screenshot

![Desktop preview of the article preview component](./design/desktop-preview.jpg)

### Links

- Solution URL: [github.com/dungnm02/article-preview-component](https://github.com/dungnm02/article-preview-component)
- Live Site URL: [dungnm02.github.io/article-preview-component](https://dungnm02.github.io/article-preview-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Flexbox
- Mobile-first workflow
- Vanilla JavaScript (ES module), no dependencies
- [Manrope](https://fonts.google.com/specimen/Manrope) via Google Fonts

### What I learned

**A centred floating tooltip does not fit at the low end of the desktop range.** The
desktop layout kicks in at `48rem` (768px), but the share panel is 248px wide and
anchored to a button that sits 40px inside the card's right edge. Centring it with
`left: 50%; transform: translateX(-50%)` only fits once the viewport reaches 866px —
below that it left the viewport, clipped the Pinterest icon, and forced a horizontal
scrollbar. Measured `document.documentElement.scrollWidth` was 797 at a 768px
viewport.

The fix was to split the media query rather than the layout: the row layout starts at
`48rem`, the panel is right-anchored there, and the centred placement the 1440px
mockup shows resumes at `56rem` (896px), which leaves 30px of slack over the 866px
minimum. The arrow is repositioned to match so it still points at the button centre
at every width.

```css
/* 768px+: right-anchored, always inside the viewport */
.tooltip { right: -8px; }
.tooltip::after { right: 12px; }

/* 896px+: centred, matching the mockup */
@media (min-width: 56rem) {
  .tooltip,
  .tooltip::after { right: auto; left: 50%; transform: translateX(-50%); }
}
```

**A disclosure widget's panel has to follow its trigger in the DOM.** My first pass
put the share links before the button, which meant that pressing the button and then
Tab skipped straight past the links it had just revealed. Reordering the markup and
restoring the mobile appearance with `order: -1` fixes the tab order without changing
what you see.

**One `gap` cannot express this design's vertical rhythm.** The stack is 12px from
title to description but 32px (mobile) / 20px (desktop) from description to the
author row. A single `gap: 12px` was 20px too tight, and `justify-content: center` on
the desktop card was quietly hiding the error by redistributing the leftover space.
Two tokens and a `margin-top` express it honestly:

```css
.card-content-container { gap: var(--gap-stack); }
.extra-information { margin-top: calc(var(--gap-author-row) - var(--gap-stack)); }
```

**Forcing every icon to one square size distorts the ones that aren't square.**
`icon-twitter.svg` is intrinsically 20×17 while the other two are 20×20, so
`width: 20px; height: 20px` stretched the bird 18% vertically. `height: auto` with
`align-items: center` is all that was needed.

**Hover states are easy to get backwards.** Lightening the share button's background
to `--grey400` dropped the icon to 1.80:1 against it, which is *worse* than the 3.58:1
resting state and below the 3:1 WCAG non-text minimum. Darkening to `--grey500` with
the white icon variant gives 4.09:1.

### Known deviations from the design

- The hero image is 200px tall on mobile; the mockup measures 203px.
- Card inline padding drops from 32px to 24px below 340px. The share bar needs
  206.5px of content box, and at 320px — the floor the style guide asks you to test —
  32px padding leaves only 1.5px of clearance before the button collides with the
  Pinterest icon.
- The share panel is right-anchored between 768px and 895px rather than centred, for
  the reason described above.

Verified against the mockups by comparing text cap-top positions at 1:1 scale. Worst
case is 2px, all of it in the author row's internal leading:

| | design | this solution |
|---|---|---|
| desktop title cap-tops | 39, 67, 95 | 39, 67, 95 |
| desktop description cap-tops | 134, 154, 174 | 134, 154, 174 |
| desktop card height | 280 | 282 |
| mobile title cap-tops | 42, 66, 90 | 42, 66, 90 |
| mobile content height | 312 | 311 |

### Accessibility notes

- The share control is a `<button>` with `aria-expanded` and `aria-controls`. The
  panel is removed from the accessibility tree when closed (`display: none` on
  mobile, `visibility: hidden` on desktop) rather than just visually hidden.
- Escape closes the panel and returns focus to the trigger.
- Type is sized in `rem` and letter-spacing in `em`, so browser font-size
  preferences are honoured.
- **The design's own palette fails WCAG 1.4.3 contrast** and I kept it for fidelity:
  the description is 4.09:1, the date 2.24:1, and the "SHARE" label 3.36:1, against a
  4.5:1 requirement. The attribution line is mine rather than the design's, so that
  one was raised from 3.63:1 to 6.68:1.
- Not verified: real screen-reader output and touch-target behaviour on a physical
  device. Everything above comes from measured render geometry and computed contrast.

### Continued development

The contrast tradeoff is the part I would revisit. Shipping text at 2.24:1 to match a
JPEG is the wrong instinct outside a design-fidelity exercise, and I would like a
better habit than "match the mockup, note the failure" — probably darkening the token
and flagging the deviation to the designer instead.

## Author

- GitHub - [@dungnm02](https://github.com/dungnm02)
