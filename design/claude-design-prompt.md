# Claude Design prompt

Prompt for Claude Design, written by Claude Code, given together with [decisions.md](../decisions.md). It uses the random
string trick from https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world.

```
Build the landing page described in decisions.md. That file is the brief: who the page is for, what it has to achieve and how its success will be measured.

Follow this procedure:

1. Generate a long, random alphanumeric string using a shell script.
2. Define the creative direction (color scheme, layout, typography, etc.) based on the string. Look beyond the surface for subpatterns, special numbers, anything that inspires you.
3. Use your judgment to bring this direction to life and make it look great.
4. Don't reveal the string in the design. It's only for your inspiration.

What the page needs:
- An educational landing page that explains what a data product is, for managers at large companies who have problems with their data and can decide on a purchase or get one started. Assume they know nothing or only a little about data products. Start with the basics and move towards more complex ideas.
- Use "data product" in the data mesh sense (Zhamak Dehghani): data that the team which creates it owns and serves to other teams as a product, with a named owner, documentation and quality guarantees others can rely on. Experts may read the page, so every claim about data products must be accurate.
- One small interactive element on the landing page itself, such as a mini game, that teaches one basic idea quickly and makes the visitor want to learn more.
- Clear paths to the other pages of the site, which cover deeper topics. Those pages don't exist yet, so make them fake doors: a click shows a short "coming soon" message instead of a broken link.
- The site belongs to a fictional company that sells software and services for data products. Invent a neutral name for it. Don't use the name or look of any real company. The final call to action leads to that company's product site, where visitors can request a demo. That link is a fake door too.
- Mark each section, the interactive element and every call to action with a data attribute, so scroll depth, time per section, interaction starts and completions, and clicks can be tracked later.

Technical:
- Static HTML, CSS and JavaScript, no backend and no tracking scripts. It will be hosted on GitHub Pages.
- Add <meta name="robots" content="noindex"> to the page.
- It has to work well on mobile and load fast.
- Plain, concrete English copy, no buzzwords.
```
