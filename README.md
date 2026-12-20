# My First CSS Playground

This little repository is pure nostalgia — it holds **my very first playful experiments with HTML and CSS**.

Long before frameworks, build pipelines, or production apps, there was just a blank editor, a handful of `<div>`s, some border-radius magic, and the unforgettable thrill of watching a yellow smiley face or a blinking little character suddenly appear in the browser.

Looking back at the original files now makes me smile — complete with tiny beginner typos like `<metacharset="UTF-8" />`, `min-height: 100v;`, and `tranform: translateX(...)`. Those little imperfections are proof that I was learning by curiosity, trial and error, and pure joy.

I cleaned up the typos and layout just enough so everything renders nicely in modern browsers — while keeping every original shape, color, and animation faithful to the very first time I fell in love with CSS.

## What's Inside

| File | Creation |
| --- | --- |
| `index.html` | Simple landing page linking both creations |
| `msg.html` + `c.css` | **CSS Emojis** — Four expressive faces (*Smile*, *In Love*, *Angel* with a floating sky-blue halo, and *Angry*) crafted purely from divs, borders, gradients, and `::before` / `::after` pseudo-elements |
| `practice.html` + `v.css` | **Please Wait Loader** — A 7-dot staggered spinning loader paired with an animated yellow little character with sparkling eyes and falling tears |

## How to View

Open [`index.html`](./index.html) directly in any browser — zero dependencies, zero JavaScript, just love and CSS.

## Tiny Beginner Typos Cleaned Up

- `<metacharset="UTF-8" />` → `<meta charset="UTF-8" />`
- `<div class=s>` → `<div class="s">`
- `background: white transparent;` → `background: transparent;`
- `min-height: 100v;` → `min-height: 100vh;`
- `tranform: translateX(...)` → `transform: translateX(...)`
- Fixed emoji positioning with Flexbox so they line up cleanly across screen sizes
- Added `<!DOCTYPE html>`, `lang`, `viewport`, and proper keyframe cleanup in `practice.html` / `v.css`

> *To anyone just starting out: keep your messy first folders. One day they'll be your favorite ones to look back on.*
