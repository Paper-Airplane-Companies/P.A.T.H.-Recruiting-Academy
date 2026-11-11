# brandonlabonte.com (P.A.T.H. Recruiting Academy)

## What this site is for
A visitor should understand PATH in under ten seconds, trust that Brandon has done the work, and know exactly how to book him for training, consulting, or speaking.

## Audience
Recruiters, TA leaders, HR leaders, hiring managers, and construction and skilled-trades executives. Also event planners looking for a speaker.

## Stack
Plain static HTML, one shared style.css and script.js, hosted on GitHub Pages under Paper-Airplane-Companies. Custom domain in CNAME is brandonlabonte.com. No build step.

How to run it locally. Open the HTML files directly or run `python3 -m http.server 8000` from the repo root and visit http://localhost:8000.

## Pages
index.html, about.html, framework.html, services.html, speaking.html, better-hiring-conversations.html, contact.html, thank-you.html, plus newsletter issues in articles/ (issue-N-slug.html). sitemap.xml and robots.txt at the root.

## Brand
Navy (#0f2747, #0b1d35), gold accent (#c6a96b), charcoal text, soft gray backgrounds. Colors live as CSS variables at the top of style.css. Reuse them. Do not add new colors without a reason.

## Facts you may use
P.A.T.H. stands for Purpose, Alignment, Trust, Hire. It applies to both sides of the hiring table. Better Hiring Conversations is Brandon's book built on PATH. Do not call PATH scientifically proven. Do not describe it as a sales system. Do not present NEPQ or SPIN as part of the brand.

Brandon's writing rules (apply to every word that ships)
- No emojis. No em dashes. Avoid semicolons. Avoid colons in body copy.
- Short, direct sentences. Sounds like an operator talking, not a brochure.
- Banned phrases include "game changer", "unlock your potential", "take it to the next level", "synergy", "let's dive in", "in today's fast-paced world".
- Never invent facts, stats, testimonials, quotes, pricing, credentials, client names, or results. If something is missing, leave a clearly marked TODO for Brandon instead of filling the gap.

## How work gets done here
- Use the agents in .claude/agents for focused work. site-designer for layout and visuals, copy-editor for words, seo-specialist for search, content-publisher for new posts, qa-reviewer before anything ships.
- Every change ends with a qa-reviewer pass.
- Make changes on a branch and open a pull request. Do not push straight to main.
- Prefer turning things off (commenting out, hiding) over deleting while a change is in progress. Clean up at the end.
