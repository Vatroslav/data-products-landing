# Decisions

The thinking behind the page, in the order the decisions were made.

## Executive summary

The brief asked for a small landing page "about data products". I took "about" as the key word, so the page explains
what a data product is instead of selling one straight away.

- The page is for managers in large companies who know little or nothing about data products, but can decide on a
  purchase or at least get it started (sections 1, 3 and 6).
- "We" are Orrikin, a made-up company that sells software for data products. Large companies buy through sales, so the
  page leads people to the product page, where they can request a demo. Its other job is to get them to open more pages
  of the guide (sections 5 and 6).
- The game starts from a real problem. When my wife, a consultant, finds something recorded wrongly in production, she
  asks team after team where it came from, and often hears that she should ask someone else. In a few taps the game
  shows that, and then how the same line works with data products. It's short on purpose, because it should only
  illustrate the point. She saw it and said something like that would come in really handy for her (sections 9 and 11).
- I dropped the first design because the game felt squeezed in, with too much text before it. I expect a manager would
  scroll past that text (section 10).
- While polishing, I added a red arrow pointing at the game, because even to me it wasn't obvious that the blocks are
  clickable. I accepted Claude Code's fixes, including how the page describes a guarantee: in data mesh it's a promise,
  plus a check of whether it's kept. Links to pages that don't exist open a short note instead of leaving the page. The
  main CTA became "See the product" instead of "Request a demo", because people should first see what we offer
  (section 12).
- The main number is how many visitors click "See the product". I expect 10-15%, and below 5% I'd change the page. I
  also track how many visitors start and finish the game and open more guide pages. Demo requests and purchases are the
  real goal, but they happen later, on the product page, so I won't judge the page by purchases early on (section 13).
- Claude Code wrote the prompts for Claude Design and polished the page with me, and ChatGPT researched the benchmarks.
  Time spent, split into thinking and building, is in [time-log.md](time-log.md).

## 1. Who is the page for?

First question: who are we making the page for? Who will read it? Who is the target audience? What do we want to
achieve with the page?

The brief only says "a small landing page about data products". I'm taking "about" as the key word. So I won't build a
page that sells some imaginary (or real) product, but a page that explains what a data product is.

That means the page is for people who, for some reason, need to find out what a data product is. They could be:

- managers in large companies that have problems with their data, problems a data product approach would solve
- developers who have heard the term and want to understand it better
- teams building products that rely on AI, who still want to understand some things
- AI agents themselves, who want to get all the info in one place

Of all of these, because the task is just a landing page, I'm leaving AI agents out of this solution. They probably
already have built-in knowledge about data products, and if they don't, they can fill that gap very quickly.

## 2. Their problem and their need

Now that I know who the page is for and why they came to it, I need to understand their problem and their need
better.

Normally I'd do this through a somewhat longer discovery process, ideally including conversations with people, keeping
to Mom Test questions. But since this is an assignment in an interview process, I'll make some assumptions and go
ahead as if they had been confirmed through discovery.

So, the basic problem of the people who come to this page is that they don't know what a "data product" is. Maybe
they heard the term and googled it. Maybe someone sent them the page as a good explanation. Maybe the AI agent they
work with gave them the page, because it explains the idea easily through its interactivity. And maybe they don't even
know the term "data product", but they still somehow reached the page while trying to understand a solution to their
problems.

So their need is to understand what a data product is in a simple and quick way, without having to read expert
articles or long blog posts with just a few images. What will hold their attention and make them actually learn
something is the interactivity of the page, for example one or more small games on the page - because games, as an
interactive medium, engage a person's brain much more than reading alone.

## 3. Levels of knowledge, and what fits in 4 hours

People who come to the page will have different levels of knowledge about data, about products and about data
products themselves. This page won't be for people who already know the subject well, but it will help people who know
nothing and people who know something. The page can start by introducing a person to the basics and then move on to
more complex topics.

I need to keep in mind that this is a landing page and that I only have 4 hours, not that I'm creating an actual
finished product. That's why some parts can be built as a fake door, but the landing page still needs to be
interesting enough for anyone to click anything on it.

## 4. How we know the page works

How do we know the whole (fictional) site has achieved what it set out to do? The visitor correctly solves the tasks on
the site.

That gives clear metrics: the number of people who start a task, the moves they make, task completion, a score per
task, the number of wrong moves, etc. From that we can analyse which wrong moves are the most common, and then improve
the site to help people with that part or draw their attention to it - or deliberately let them make the mistake,
because that's how they learn best.

To design tasks like these, it would be good to talk to someone who designs educational tasks for a living, but for
this landing page test we'll skip that.

## 5. What the landing page itself has to do

Also, since we're only building a landing page and not the whole site, maybe there won't even be tasks on the landing
page. Their right place is in individual sections within the site, which usually wouldn't be on a landing page as
such.

That means the job of the landing page, like that of almost every other landing page, is to get the visitor to open
some of the other pages within the site. So the landing page has to interest them enough that they want to spend more
time with us.

That immediately gives us metrics for ourselves - from the classic ones, like how many people scroll further down the
page, how many of them linger on which parts of the page, and which buttons they click to go to other pages within the
site; to more advanced ones that can help us identify a person's knowledge before and after they go through our site.

There will still be something interactive on the landing page itself, because it helps the person move on to the other
pages within the site.

## 6. Who we are, and what we want from this

All of this leads to a question I maybe should have asked at the start - who are we, and what do we want to get from
this landing page and the whole site (apart from a job at Soda 😁)?

If we're an educational institution, our goal is for people to enrol in our educational programme, which will teach
them what our page made them realise they don't know.

If we're a product company that sells its services for data products, our goal is to educate people that they need a
data product even when they don't know it - and there are many such companies. For this assignment, I'll assume this
is where we fit.

So our goal is for the visitor to learn that the data product approach is something they need in their company, and
then to go from this site to our product's site, where they can request a demo. Large companies don't buy a licence
straight from a website, but through sales: a demo, negotiations, a contract, often months later. That's why the main
conversion we measure on the web is the number of demo requests from people who came from this site, and the final
conversion is the number of licences bought by those people. It's not enough to look only at the number of visitors
who went from the educational site to the sales site, because if they don't buy the product, we get nothing out of it,
and we need to investigate why they don't buy and whether the educational site is sending the wrong type of visitor.
But we need to take into account that people often won't request a demo right away when they visit; it will stay at
the back of their mind, and they'll come back sometime later.

This tells us that the primary group of visitors we tailor the landing page to are managers in large companies with
the power to decide on a purchase, or at least the power to get that question seriously started.

Now we have a clear north star metric for our educational site: the percentage of visitors who end up buying a
licence for our product. Since the purchase comes months later, the percentage of visitors who request a demo gives us
an earlier signal.

When I create metrics, I like to define expected numbers and thresholds right away, so I know whether what I've built
behaves as I expected, better, or worse - which also makes a kill decision easier.

To set the numbers here, I'd research industry standards and set thresholds accordingly. Actually, I'd probably lower
them a bit, because these are 2 separate sites - one only educates, the other sells - while most of the industry has
both within one site, so the industry standard numbers will reflect that.

Researching industry standard metrics is faster today than ever. I'll put ChatGPT to work researching them, and define
the prompt together with Claude Code. The prompt Claude Code created can be seen
[here](research/benchmarks-prompt.md).

## 7. Time check

Up to this point, about an hour has gone into thinking, without a single line of code written, and I don't think
that's wasted time. I think it was Einstein who said that if he had an hour to solve a problem, he'd spend 80% of the
time thinking about it and only 20% solving it. I won't split the time for this assignment quite like that, because
what I actually build matters too, so I'll move on to building soon - first the design, through Claude Design.

ChatGPT did the research really fast. First I'm giving it to Claude Code to check whether it's what we need or
whether ChatGPT missed the point.

ChatGPT's research answered our questions. The full research is available [here](research/benchmarks-report.md).

## 8. Design

I asked Claude Code to write the prompt for Claude Design, using the random string trick from
https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world. The prompt can be seen
[here](design/claude-design-prompt.md).

## 9. The interactive element

While I was having lunch, I was thinking about the interactive element on the landing page. I started from the fact
that my wife, as a consultant at a company, often asks several different people where something is in the database,
until she manages to put together the info she needs. When I described to her what a data product is, she said it
would be useful for them. So I thought about what a manager from a company like that would need as proof, to see that
a data product is the solution they need.

My wife often runs into the problem that something in production is strange or recorded wrongly, maybe as the result
of some bug, so she tries to figure out how it was recorded, where, why, etc. To find out, she has to ask several
different people and teams, and it's not rare to hear that she should ask someone else.

To illustrate this, I remembered it could be interesting to try something similar to
[nestworks](https://github.com/Vatroslav/nestworks), a game I was developing earlier, modelled on video games with a
similar theme. During lunch I didn't come up with a detailed idea, but I knew the user mustn't spend too much time on
the game. The interactive element should only serve to illustrate how a data product changes their current situation.

## 10. The first design

After lunch, when I reviewed what Claude Design had made, I saw that the result was visually nice, but I wasn't
satisfied enough with it. The interactive element felt like it had been squeezed in afterwards, just so there would be
one, and there was too much text before it. I expect a manager would just scroll past that text and wouldn't bother to
understand what a data product is. The first solution can be seen
[here](https://vatroslav.github.io/data-products-landing/design/first-attempt/).

That's why I decided to go with a new prompt, in which I'll describe the game idea in more detail, but also the
constraint that we're not making a real game.

I asked Claude Code to write a new prompt for Claude Design, with a more detailed description of what I want. The
prompt can be seen [here](design/claude-design-prompt-2.md).

## 11. The second design

I was much more satisfied with the second solution, and I also checked it with my wife, directly in Claude Design. She
confirmed that something like that would come in really handy for her. Now it's time to polish that design. For that,
I decided to hand it over to Claude Code, because it's easier for me to explain to it what I need, and I can trust it
to put it together using all the tools it has available. The initial version of the second solution can be seen
[here](https://vatroslav.github.io/data-products-landing/design/second-attempt/).

## 12. Polishing

I polished the page with Claude Code, on the live page, which I reviewed on a computer and on a phone.

Claude Code first suggested four small fixes. I went through each one before deciding, and accepted all of them:

- on the fourth question, the text still talked about three people
- the counter counted taps, not people, so tapping the same machine again no longer increases it
- the text mentioned the €1,240.00 amount before the wrong amount reached the invoice
- the guarantee was described as a check that holds data back, but in data mesh a guarantee is a promise, plus a check
  of whether it's kept

My own changes:

- At the top I needed an arrow pointing at the game, so the user knows they should click or tap. Even to me it wasn't
  the most intuitive that I should click on the blocks, so I was sure some users would just scroll past without watching
  the animation. I imagined a red arrow from the question mark after "Who can tell you why?" to the game, with red text
  next to it. I wanted the text red because it pops out of the page. While the text sat straight under the arrow, it
  looked lazily done, so now it runs along the arrow and follows its curve.
- On mobile I decided the arrow isn't needed, because everything comes one after another. But it was important to me
  that the interactive part comes into focus first, and only then the explanation. So the same text sits above the game,
  and the switch and the counter are below the explanation of what to tap.
- At first I tested the mobile view in Chrome DevTools (F12), where it said "Click", so I asked for "Tap a team to ask".
  When Claude Code explained that the word depends on the device ("Tap" on a touch screen, "Click" with a mouse), that
  seemed a smarter way to me, so I went back to it.
- I noticed that on every drawn block the black header spilled over the rounded frame, and a strange purple fragment,
  which turned out to be a badly drawn owner icon. Both are fixed.
- No link may lead away from the page. Instead, a popup opens that briefly explains the landing page was made as part of
  a hiring process. I decided this because I didn't want to send people from the page to something that could one day
  become a real link, or to an error page. The only exception is the link to Zhamak Dehghani's original 2019 article on
  data mesh, which I asked to add.
- The line to the Finance report in the data mesh picture looked odd. I suggested putting the white square on the right,
  the text to the right of it, and having the line go to the left side of the square.
- On mobile there was too much empty space under the explanation, so its height now follows the text.
- Text mustn't break early when there's still empty space, so the section intros now use the full width. This is one of
  the AI-isms I've noticed in my own work too, so I try to watch out for it.
- I changed one more thing: the main CTA isn't "Request a demo" but "See the product", because I remembered that we
  first lead the user to see what solution we offer them, before they actually request a demo or pay for the product.

## 13. Metrics

Now that I have the page, I need to define what gets measured, and which numbers and thresholds we look at. I can take
all of that from the earlier [ChatGPT research](research/benchmarks-report.md). The most important thing is to count how
many visitors click our main CTA, but it's also important to count other things, so we can track how well the page
educates people.

| What I measure | Event on the page | I expect | Below this, I change the page |
|---|---|---|---|
| Visitors who click the main CTA, "See the product" | `cta_click` on `product-header`, `product-final` | 10-15% | 5% |
| Visitors who start the game | `interaction_start` | 30-45% | 20% |
| Of those who start it, how many open the product card at the end of the game | `interaction_complete` | 55-65% | 40% |
| Visitors who open one more guide page (the landing page's job from section 5) | `fake_door` on the guide pages | 40-50% | 30% |

Demo requests and purchases are still the real goal (section 6), but they happen on the product page, weeks or months
later. I expect demo requests from about 0.1-0.3% of this page's visitors. I won't judge the page by purchases early on,
because they only show reliably after 9-12 months. For the numbers in the table, about 1,000 visits is enough to decide.
