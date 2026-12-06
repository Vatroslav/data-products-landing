# What is a data product? — landing page

Static page (single `index.html`, no dependencies, no backend, no tracking scripts). Drop it in the repo root for GitHub Pages. `noindex` is set.

## Structure

| Station | `data-track-section` | Purpose |
|---|---|---|
| 00 | `interaction` | Factory floor. "Today" vs "With data products" |
| 01 | `definition` | Owner, documentation, guarantees |
| 02 | `what-changes` | Today vs with a data product |
| 03 | `what-it-is-not` | Catalog vs data product, plus five "not"s |
| 04 | `data-mesh` | The four principles (Dehghani) |
| 05 | `how-to-start` | Five steps |
| end | `final-cta` | Demo request (fake door) |

## Tracking hooks

Nothing is sent anywhere. The page pushes events to `window.lpTrack.events` and fires a `lp:track` DOM event, so any analytics tool can be attached later with a single listener:

```js
document.addEventListener('lp:track', e => analytics.track(e.detail.type, e.detail));
```

| Event | When | Attributes it relies on |
|---|---|---|
| `section_enter` / `section_leave` (with `ms`) | Section 40% visible / hidden | `data-track-section` |
| `scroll_depth` (25/50/75/100) | Page scrolled past mark | – |
| `interaction_start` | First tap anywhere in the floor or toggle | `data-track-interaction` |
| `ask` (`machine`, `asked`) | Each tap on a machine in "Today" | `data-track-tap` |
| `mode` | Toggle switched | `data-track-tap="mode:…"` |
| `demo_step` | Check failed / passed in "With data products" | – |
| `interaction_complete` (`source`) | Product card opened (completion) | `data-track-tap="open-card:…"` |
| `cta_click` (`cta`) | Any link/button with `data-track-cta` | `data-track-cta` |
| `fake_door` (`page`) | Click on a page that doesn't exist yet | `data-fake-door` |

`body[data-interaction]` is also set to `started` / `completed`.

## Fake doors

Every link with `data-fake-door="Page name"` opens a "coming soon" dialog instead of navigating. Remove the attribute once the page exists.
