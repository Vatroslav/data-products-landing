# Claude Design prompt, second version

Prompt for Claude Design, written by Claude, given together with [decisions.md](../decisions.md). It uses two techniques
from https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world. Technique 2 ("Be much more ambitious with your
prompts") gives the model a clear creative vision, taken from a video game genre, to base its decisions on. Technique 1
(the random string trick, also used in the [first prompt](claude-design-prompt.md)) picks the details within that
vision.

```
Build a landing page that explains what a data product is. decisions.md is the brief: who the page is for, what it has to achieve and how its success will be measured.

A first version exists at https://vatroslav.github.io/data-products-landing/design/first-attempt/. It looks good, but the interactive part feels bolted on, and it comes after so much text that a manager would scroll past before reaching it. This version is built around the interaction.

THE CREATIVE VISION

The page is a factory floor seen from above, in the style of cozy factory-building games like nestworks (https://vatroslav.github.io/nestworks/), Modulus and shapez. Take their feel, not their art. Flat coloured blocks travel along conveyor belts between small square machines. Here the blocks are data, the machines are the systems and teams that pass it along, and the end of the line is an invoice a customer receives.

One belt runs down the whole page. Each section is a station on that line, and scrolling feels like following a block from where it's created to where it's used. The mood is calm and satisfying, never busy. It still has to read as a serious page for a manager at a large company: clear headings, short copy, an obvious next step.

Within that vision, pick the details this way:

1. Generate a long, random alphanumeric string using a shell script.
2. Define the colour scheme, typography, block shapes and layout details based on the string. Look beyond the surface for subpatterns, special numbers, anything that inspires you.
3. Use your judgment to bring this direction to life and make it look great.
4. Don't reveal the string in the design. It's only for your inspiration.

THE INTERACTION COMES FIRST

Put it in the first screen, before any explanation. The visitor learns the idea by seeing it, and the rest of the page names what they saw.

The story: a customer got an invoice with the wrong amount. You have to find out where that number came from, how it was recorded and why.

1. Without data products. The wrong block rolls into the invoice. The visitor taps the machines upstream to ask where it came from. Each one sends them somewhere else, in a short speech bubble: "Not us, we only copy it from billing." "Ask the data team." "Whoever built this left last year." A counter shows how many people they've asked. After three or four taps it's clear the trail goes in circles.
2. With data products. One tap switches the same line to "with data products". The machines that produce the amount are now inside a frame: a data product with a name and an owner. A quality check at the edge of the frame stops the wrong block before it reaches the invoice, and the owner is alerted. Tapping the frame opens the product's card: the owning team and person, what the fields mean, the promises it keeps (for example "complete by 06:00, totals checked against payments"), and links to the deeper pages.

What the visitor should take away: with a data product there is one place to ask, someone answers for the data, and checks catch problems before the customer does. Finding where the data lives isn't enough on its own, because a data catalog does that too.

LIMITS

- It is not a real game. Under a minute, a handful of taps, nothing to learn, no score, timer or losing. Its only job is to show how a data product changes the visitor's current situation.
- It works with taps on a phone as well as with a mouse. Keep the animation light (SVG and CSS) and respect reduced motion.
- Accuracy matters, because experts may read the page. Use "data product" in the data mesh sense (Zhamak Dehghani): data that the team which creates it owns and serves to other teams as a product, with a named owner, documentation and quality guarantees others can rely on. A data product can have more than one output, and it isn't copied: every consumer reads the same output. Don't let the visuals suggest otherwise.

AFTER THE INTERACTION

Short sections that build on what the visitor just saw: the definition (owner, documentation, guarantees), what changes for teams, what a data product is not, where it fits in data mesh, and how to start. Every section should be readable in a few seconds. Where a picture of the factory floor can replace a paragraph, use the picture.

EVERYTHING ELSE

- The site belongs to a fictional company that sells software and services for data products. Invent a name no real company uses, and don't use the name or look of any real company. The final call to action leads to that company's product site, where visitors can request a demo.
- Pages that don't exist yet, including the demo request, are fake doors: a click shows a short "coming soon" message instead of a broken link.
- Mark each section, the interaction, every tap in it and every call to action with data attributes, so scroll depth, time per section, interaction start (first tap), completion (product card opened) and clicks can be tracked later.
- Static HTML, CSS and JavaScript, no backend and no tracking scripts. It will be hosted on GitHub Pages. Add <meta name="robots" content="noindex">. It has to load fast and work well on mobile.
- Plain, concrete English copy, no buzzwords.
```
