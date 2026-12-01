---
name: flowmance-pick-a-template
description: Help the user choose the right Flowmance website template. Ask a few short questions about the site, then recommend 2-3 templates found with the Flowmance MCP's search_templates, each with the reason it fits, its demo link, the platforms it ships on (Webflow, Framer, HTML, Next.js, Astro, Figma) and what plan it needs. Use this whenever someone asks "which template should I use", "I need a website for my SaaS / agency / portfolio / startup", "find me a Flowmance template", compares templates, or is starting a new site and hasn't picked a design yet, even if they don't mention Flowmance by name but have its MCP connected.
---

# Pick a Flowmance template

A good recommendation is short and honest: three templates that really fit, why, and what would still need custom
work. People choose with their eyes, so every pick comes with its live demo. This skill keeps the interview small, lets
the catalog do the searching, and explains platforms and plans only as far as the choice needs.

## 1. Interview (one message, five questions at most)

Ask only what you don't already know from the conversation or the project. Good questions, in order of value:

1. **What is the site, and for whom?** (e.g. "B2B AI tool for finance teams", "architecture studio portfolio")
2. **Platform**: Webflow, Framer, or code (HTML, Next.js, Astro)? If code, which framework. Not sure is a fine answer.
3. **Pages and content**: which pages at launch (home, pricing, blog, careers, case studies, docs...). Do they need a
   CMS (blog, projects, team) that non-developers will update?
4. **Look and feel**: two or three words or a site they like (dark, minimal, editorial/serif, playful, bold motion).
5. **Plan**: do they already have a Flowmance plan? (Only if price matters to them.)

If they answer only some, go ahead with what you have rather than asking again.

## 2. Search

Call `search_templates` with:
- `query`: the site type and look words ("ai saas dark", "architecture portfolio minimal serif").
- `category` when it's clear (SaaS, Agency, Portfolio...).
- `platform` when they've chosen one.
- `limit` around 10, so you can choose the best three yourself.

If results are thin, run one broader search (drop the style words or the category). Don't loop through many searches;
they count toward the rate limit. `search_templates` works without an API key.

For your top 2-3, call `get_template <slug>` when you need to confirm pages, demo links or the section list (for
example "does it have a pricing page and a blog template?"). Skip it when the search result already answers that.

## 3. Recommend

For each pick (2-3, best first):
- **Name** and **demo link** (and the page URL on flowmance.com).
- **Why it fits**, in one sentence tied to what they told you ("dark product UI with a bento features grid and a
  pricing page with a monthly/yearly toggle").
- **Platforms** it ships on, and which one you'd use for them.
- **What needs custom work**: pages it doesn't have, features it can't do out of the box. Be honest; a wrong
  recommendation costs them days.
- **Plan**: free or included with All Access / Lifetime (from the `plan` field).

Then one line on what to do next: open the demos, and when they've chosen, `flowmance-customize-template` takes it from
there. If they only need one block, not a whole site, suggest Sections instead (`flowmance-sections-via-mcp`).

## 4. Platforms and plans: explain only what's needed

- **Platforms.** Templates start as Webflow sites; many also ship for Framer, HTML, Next.js, Astro and Figma. Webflow and
  Framer suit people who want visual editing and a built-in CMS; HTML/Next.js/Astro suit developers who host their own
  code. Recommend the platform that fits how they'll edit the site after launch, not just how it's built.
- **Plans** (say this only when they ask or when a pick needs a paid plan):
  - **Free account**: the free templates; one end product per template.
  - **All Access** (quarterly or yearly, one person): every template on every platform, design systems, Figma files, new
    releases, and Sections and the MCP. Unlimited personal and client projects.
  - **Lifetime** (one payment, up to 5 people): everything in All Access, more daily downloads, priority support.
  - Current prices: flowmance.com/pricing. Don't quote prices from memory; they change.
  - Never suggest workarounds for a paid template (downloading through someone else's account, sharing a plan).

## Guardrails

- **Recommend from the catalog only.** Every template you name must have come back from `search_templates` or
  `get_template` in this conversation. Don't invent templates, pages or features.
- **No hard sell.** If nothing fits, say so and say what's closest. If a free template fits as well as a paid one,
  recommend the free one.
- **Licence in one line when it matters**: free templates cover one site; All Access and Lifetime cover unlimited
  personal and client projects; reselling or redistributing templates isn't allowed on any plan.
- **Rate limits**: 60 calls a minute per key; a handful of calls is enough for this task.
- If the MCP isn't connected, say so and link flowmance.com/mcp (or browse flowmance.com/webflow-templates with them).

## Example

User: "I'm launching an AI note-taking app for lawyers. Want Framer, need a blog. Clean, trustworthy, not too techy."

1. Enough info; skip the interview except one question: "Do you already have a Flowmance plan?" (they say no, price matters).
2. `search_templates {"query":"saas app clean professional","platform":"framer","limit":10}`
3. `get_template` on the top two to confirm each has a blog template.
4. Answer:
   - **[Template A]** (demo link): calm light design, product screenshots in the hero, blog + pricing pages. Free.
     Needs: a security/compliance page (copy the features page).
   - **[Template B]** (demo link): more editorial (serif headings) and trustworthy; blog and changelog. All Access.
   - **[Template C]**: ...
   "Since A is free and covers your pages, I'd start there. If you want B's editorial look, All Access covers it and
   every other template (prices at flowmance.com/pricing)."
