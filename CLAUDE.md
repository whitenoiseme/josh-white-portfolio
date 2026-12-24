# Josh White Portfolio

A single-page portfolio site for Josh White. It positions him for construction and development project management roles: development PM, owner's rep, construction PM, project supervisor, and development associate. It is aimed at hiring managers at development and construction companies in Los Angeles.

The site says who Josh is and what he adds. It is written in his own first-person voice, and it should feel like one individual who knows what he is doing, not a firm.

## Files

- `index.html`: the whole site. HTML, CSS, and a little JavaScript (collapsible case studies, before/after slider, photo lightbox), all in one file. Fonts load from Google Fonts. There is no build step and no framework.
- `img/`: the web-sized JPEGs the page references with relative paths, including `img/thumbs/` and `img/josh-headshot.jpg`.

To preview the site, open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Rules for any changes

- **Do not add, inflate, or invent facts.** Every number, date, budget, and credit on the page has been confirmed by Josh. Ask before changing any of them. Do not claim he worked solo, and do not add people, teams, or credits that are not already on the page.
- **Keep the owner-builder statement.** The page must keep saying that the construction work was done as an owner-builder with licensed trades. Frame it positively (what Josh is: a real estate developer, project supervisor, and project manager), but never weaken or remove that fact.
- **Haven St is owner's rep work.** Josh advises the homeowner and manages the project. It is not contracting work.
- **Construction comes first.** The entertainment and music section is supporting experience. Music references stay within the credits already on the page.
- **Voice.** Confident, plain, human, first person. No firm-speak or buzzwords. Josh is at his best when a project is **complex** (never "hard"). He builds strong relationships with every team and keeps the work moving forward. Never mention chaos, craziness, or chaotic environments, and do not imply he enjoys chaos.
- **Timeline.** Show construction timelines only. Do not show home purchase dates.
- **Credit.** The page is about Josh's own experience. Keep credit to others minimal.
- **Case studies.** Keep them scannable: short key points, not long paragraphs.

## Design

- **Mood:** morning daylight. Fresh, new, crisp, calm and serene, with a current of energy. Light theme is primary; dark theme must still work.
- **Color:** a mostly monotone, warm-neutral base with exactly one accent color used sparingly. The accent may be changed in the `:root` CSS variables and applies site-wide. Keep contrast accessible. Avoid anything that reads as money or luxury (no deep green with gold, no metallic accents).
- **Layout:** simple and easy to understand. Large photos, a small labeled header and a compact spec table per project (confirmed facts only).
- **Type:** Oswald-style condensed display and Barlow-style body as already set in the file; keep the existing type system unless Josh asks to change it.
- **Photos:** every photo stays in full color. Never apply grayscale, duotone, or desaturated hovers. The monotone applies to the UI only. Clicking any photo opens a lightbox with the full, uncropped image (close button, Esc, click outside, arrows or swipe within a project).
- **Before/after slider:** the before and after images share one frame. Keep the crop of each aligned so dragging the dial reads as a smooth transition. The before photo's crop is set by `.ba-before .ba-img{object-position:...}` in the CSS.
- **Accessibility:** alt text on every photo; everything works by keyboard and touch.
- **Mobile matters.** The page must work at 390px wide with no sideways scrolling, and every photo must load.
- **Hosting.** The folder is deployed to Netlify from the GitHub repository, so keep everything static: plain HTML, CSS, and vanilla JavaScript.
