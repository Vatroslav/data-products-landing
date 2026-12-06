# Verrow Field Guide: What is a data product?

Static landing page (one self-contained `index.html`, no external requests, about 14 KB gzipped). Deploy by pushing the folder to a GitHub Pages branch. `noindex` is set.

Verrow is a fictional company. Check the name for trademark conflicts before any public use.

## Page structure

| Order | `data-track-section` | Purpose |
|---|---|---|
| 0 | `hero` | One-sentence definition, two entry points |
| 1 | `symptoms` | Three problems the visitor may recognise |
| 2 | `definition` | Definition, the three parts (owner, docs, guarantees), origin of the term |
| 3 | `exercise` | Interactive: turn a table into a data product |
| 4 | `what-changes` | Responsibilities before and after, plus the trade-off |
| 5 | `misconceptions` | What a data product is not |
| 6 | `data-mesh` | Four principles of data mesh, links to deeper pages |
| 7 | `first-steps` | Four first steps |
| 8 | `final-cta` | Demo request on the product site |

## Tracking hooks

No tracking script is included. The markup and events below are meant for whatever analytics tool is added later.

**Attributes**

- `data-track-section` + `data-track-order` on every section: scroll depth and time per section (e.g. with an IntersectionObserver).
- `data-track-interaction="table-to-product"` on the exercise, with `data-track-state` = `idle` | `started` | `completed`.
- `data-track-move` on each exercise choice (`owner`, `docs`, `guarantee`, `lake`, `dashboard`, `columns`).
- `data-track-cta` on every call to action, with `data-track-cta-type` (`primary`, `secondary`, `nav`, `deep-page`, `demo`, `product-site`, `replay`) and `data-track-destination`.
- `data-fake-door` on every link to a page that doesn't exist yet.

**Events.** The page fires `lp:track` CustomEvents on `document`:

| `detail.type` | Extra fields |
|---|---|
| `interaction_start` | `interaction` |
| `interaction_move` | `interaction`, `question`, `move`, `correct`, `moveNumber` |
| `interaction_complete` | `interaction`, `moves`, `wrong`, `ms` |
| `interaction_reset` | `interaction` |
| `fake_door_open` | `cta`, `destination` |

```js
document.addEventListener("lp:track", e => console.log(e.detail));
```

`interaction_move` with `correct: false` gives the "most common wrong move" analysis from the brief: group by `question` and `move`.
