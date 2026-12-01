---
name: flowmance-sections-via-mcp
description: Find a Flowmance section (hero, pricing, features, FAQ, footer and 1,000+ more from premium Webflow templates) and add it to a Next.js, React, Astro or plain HTML project through the Flowmance MCP, with its fonts and its original motion working. Use this whenever the user asks to add, insert or "drop in" a section, says "use a Flowmance section", "find a hero like Kairon's", "add a pricing block with a toggle", wants a designed landing-page section in code, or has the Flowmance MCP connected and is building a page, even if they don't say "Flowmance" or "MCP" outright. Also use it to fetch a section's Framer or Figma link for a designer.
---

# Add a Flowmance section through the MCP

Flowmance Sections are cut from real, live Webflow templates. Each one ships as HTML, React/Next.js and Astro code that
carries the template's own CSS, fonts and motion (Webflow interactions plus GSAP), run by a small Flowmance loader. Done
right, the section looks and moves exactly like the live template. Done carelessly (fonts left out, the runtime not
downloaded, the root attribute removed) it renders as plain text in Arial with half its elements invisible. This skill
is the careful way.

## What the MCP gives you

Server: `https://www.flowmance.com/api/mcp` (Streamable HTTP, `Authorization: Bearer fm_live_...`). Six tools:

| Tool | Use it for |
|---|---|
| `search_sections` | Find candidates. `query`, `type` (Hero, Pricing...), `style` tags (dark, bento, serif...), `template`, `platform`, `free_only`, `limit` (max 20). No code, no key needed. |
| `get_section` | The files for one section and one platform (`html`, `nextjs`, `astro`), its fonts, whether it needs the motion runtime plus a signed download URL (valid 10 minutes) and the exact `curl -o` line, and short how-to text. |
| `get_fonts` | Only the font list for one section. Cheap; use it when something "looks different". |
| `get_section_links` | Framer component link and Figma frame links (desktop and 390 px). For designers, not code. |
| `search_templates` / `get_template` | Browse whole templates; `get_template` lists a template's section ids and its DESIGN.md. |

If the tools are missing, the user has not connected the server. Point them to flowmance.com/mcp, which has copy-ready
setup for Claude Code, Cursor and Claude Desktop (see `references/setup.md`). Do not try to scrape flowmance.com instead.

## Steps

### 1. Pin down the project and the need
Before searching, know:
- **Framework**: Next.js (App or Pages Router), React (Vite etc.), Astro, or plain HTML. Read `package.json` /
  `astro.config.*` rather than asking when you can. React projects use the `nextjs` files.
- **What the section must do**: type (hero, pricing...), content shape (3 plans with a monthly/yearly toggle, 6 logos...),
  mood (dark, serif, bento, minimal), and whether motion matters to them.
- **Where it goes**: which page/route and between which existing blocks.

Webflow users: v1 of the MCP does not deliver Webflow pastes. Send them to the section's page on flowmance.com
("Copy for Webflow") and use the `flowmance-paste-and-keep-motion` skill. Framer or Figma users: `get_section_links`.

### 2. Search and offer 2-3 options
Call `search_sections` with the type, a few style words and `platform` set to their framework. Prefer one query with
good filters over many loose ones (calls count toward the rate limit). Show 2-3 results, each with:
name, template, one line on why it fits, the thumbnail or page URL so they can see the motion, and **free or paid**.

If the user is on a free account, either filter with `free_only: true` or say plainly which options need All Access or
Lifetime. Let the user pick; the look is their call.

### 3. Fetch the files
Call `get_section` with the chosen `id` and the platform. Read the whole answer before writing anything: the how-to text
is specific to that section (some need the runtime, some need nothing).

If it answers with a plan or key message ("Create a free key at flowmance.com/account", an upgrade link), relay it as is
and stop there for that section. Never look for another route to paid code.

### 4. Place the files
Follow the platform's notes in `references/platforms.md`. The constants across all of them:
- **Keep the root `data-fm-section="<id>"` attribute.** The CSS is scoped to it and the loader boots motion by it.
- **Keep class names and their prefix** (e.g. `kr-`). Section CSS, interaction data and scripts all point at them.
- **Keep the CSS file as shipped.** Restyle with an override file loaded after it (see `flowmance-customize-template`).
- **Keep the header comment** that names the section and template; it is how the user (and support) can trace it later.
- Don't convert `<img>` to `next/image` or wrap the markup in your own components during the first pass. Get it working
  exactly as shipped, verify, then refactor if the user wants.

### 5. Download the motion runtime (when the section needs it)
`get_section` says whether the section needs the shared runtime. If it does, it gives a signed URL that **expires after 10
minutes**, the `curl -o` command and the target path. Run that command right away, unchanged, from the project root. If it
has expired, call `get_section` again for a fresh URL rather than guessing a public path.

The runtime is one shared file (~700 KB) for every Flowmance section on the page: download it once per project, not
once per section. The file is `js/flowmance-webflow.js` for HTML and `webflow-runtime.ts` for Next.js and Astro (Webflow's own
interaction engine, unchanged; it has no version number). If the file already exists in the project, keep it and skip
the download. The GSAP motion is inline in each section's own files, so it needs no separate download.

### 6. Add the fonts
Section CSS names exact font families. Without them, text falls back, wraps differently and the section grows taller,
which also shifts scroll-triggered motion. From `get_section` (or `get_fonts`):
- **Google fonts**: the HTML/Astro files already carry the `<link>`. In Next.js, either keep the `<link>` in the root
  layout's `<head>` or use `next/font/google` and make sure the CSS family name the section uses still resolves (set
  `variable` and map it, or keep the `<link>`). Keep every weight the section lists.
- **Uploaded / commercial fonts**: Flowmance ships the family names and file names, never the font files. Tell the user
  which files to add, from their own licensed copy, and write the `@font-face` rules with those exact family names.
  Until then, name a close free fallback and say the section will look slightly different.

### 7. Verify before calling it done
Run the dev server and check in a real browser:
1. Desktop (~1440) and phone (390) widths.
2. Load the page fresh: intros play, nothing stays invisible. Then scroll through the section: scroll-in and scrubbed
   motion run. Hover the buttons and cards.
3. Console: no errors from the section. A 404 on the runtime means step 5 was skipped or the path is wrong.
4. Computed font family on the main heading is the intended one.

If you can drive a browser, record or screenshot the first frame and the end state. If you can't, say what you could not
check instead of claiming it works.

### 8. Tell the user what you did
Files added and where, the runtime and fonts step, what still needs them (e.g. "add your licensed Neue Montreal files to
`public/fonts/`"), and the licence line below.

## Guardrails

- **Plans and licence.** Use only what the user's plan unlocks; the server checks this, so don't work around it. Free
  sections with a free account cover one end product; All Access and Lifetime cover unlimited personal and client
  projects. Reselling, redistributing or publishing the sections (a UI kit, a public repo of sections, a template you
  sell) is not allowed under any plan. The full terms are on flowmance.com/license.
- **Attribution and notices.** Flowmance itself does not require a credit, but keep the files' header comments and every
  third-party notice that ships with them (font licences, icon licences, library headers). Never strip a notice a licence
  requires.
- **Rate limits.** 60 calls a minute per key; `get_section` 50 a day on a free account, 500 on paid, and
  `get_section_links` counts toward the same daily number. Search once, fetch only the section the user picked, and
  don't pre-fetch "just in case". On a limit message, report the reset time it gives and stop retrying.
- **Keys.** Never print, log or commit the user's `fm_live_` key. If it shows up in a file you're editing, leave it out
  of your output and suggest an env var or the client's own config.
- **Signed URLs** are personal and short-lived; don't paste them into code, docs or commits.

## Example

User (Next.js App Router, All Access): "Add a dark SaaS hero with an animated gradient to the home page."

1. `search_sections {"type":"Hero","style":["dark"],"query":"gradient saas","platform":"nextjs","limit":5}`
2. Offer: Kairon 02 "hero gradient orb" (orb animates in, split-text heading) · Altrum 02 · Optune 03, with page links.
3. User picks Kairon 02. `get_section {"id":"kairon-02","platform":"nextjs"}`
4. Write `components/flowmance/kairon-02/Section.tsx` and `section.css` as shipped; import into `app/page.tsx` above
   the existing features block.
5. Run the returned `curl -o ...` for the runtime once.
6. Fonts: Instrument Sans, JetBrains Mono, Newsreader (Google) -> `<link>` in `app/layout.tsx`.
7. `npm run dev`; check 1440 and 390: orb fades in, heading splits in, no console errors, heading font is Instrument Sans.
8. Report files, fonts, and that the section is covered by their All Access licence for this and client projects.
