# Morning Exercises — Interactive Data Report

---

## Exercise 1 — Investigate the Data

**Goal:** Have Claude analyse the dataset in `data/` and explain what it contains and what interesting insights can be uncovered.

1. Point Claude to `data/` (`data/countries.csv` and `data/countries_history.csv`) and ask it to inspect the data (columns, coverage, missing values, distributions, and notable outliers).
2. Ask Claude to explain the dataset to you and suggest interesting insights — from simple comparisons to deeper multidimensional patterns (e.g. clusters, rule-breakers, or "statistical twin" countries across many features).
3. Review Claude's ideas and decide which insights are worth highlighting.

---

## Exercise 2 — Build a Visual Web Page

**Goal:** Turn the data and insights into an interactive web page.

1. *(Optional)* Install a planning/alignment or frontend skill (e.g. Matt Pocock's skills, Superpowers, or `frontend-design`), or ask Claude to interview you briefly before building.
2. Ask Claude to create a web page that presents interesting visualisations and insights from the data.
3. Open the web page in your browser and inspect what Claude built on its own.

---

## Exercise 3 — Refine to Your Taste & Judgement

**Goal:** Push the web page past generic defaults so the charts and visual language match your own taste and judgement.

1. Critique the charts and design — swap weak chart choices for better ones (e.g. bar, dot, or slope charts instead of pie charts) and push for a clearer, more interesting visual language (hierarchy, color, typography, annotations, interactivity).
2. *(Optional)* Enable browser control (`claude --chrome` or Playwright MCP) so Claude can see the live web page and fix visual or layout issues itself.
3. Iterate until the web page matches your judgement and looks genuinely compelling.

---

## Exercise 4 — Save Your Design Language as a Skill

**Goal:** Capture your data visualisation taste and rules as a reusable skill.

1. Ask Claude to save your refined web page's data visualisation design language (chart preferences, what to avoid, color palette, typography, layout, and insight framing) into a custom skill (e.g. `.claude/skills/data-viz-design/SKILL.md`).
2. Read the generated `SKILL.md` to check what rules Claude extracted.

---

## Exercise 5 — Scale with Parallel Subagents

**Goal:** Use your saved skill and parallel subagents to add 3–4 new visual sections to your web page from short prompts.

1. Start a fresh Claude Code session (`/clear`).
2. Pick 3–4 short questions (or write your own), for example:
   - *"Beer vs. wine vs. spirits countries — how do they differ in climate, diet, and happiness?"*
   - *"Work less, live better? Happiness and GDP per hour worked across countries."*
   - *"Who is Belgium's (or your country's) closest statistical twin across all 60+ dimensions?"*
   - *"Biggest leaps since 2000 in renewable energy, internet access, or life expectancy."*
   - *"Big Mac prices, food budgets, and what the world actually eats (sugar, meat, oils & fats)."*
3. Ask Claude to spawn **parallel subagents** — one per question — each analysing `data/` and building a new visual section using your `data-viz-design` skill.
4. Combine the new sections into your web page, open it, and check whether all of them match your visual taste automatically.
