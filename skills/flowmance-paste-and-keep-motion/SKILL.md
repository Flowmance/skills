---
name: flowmance-paste-and-keep-motion
description: Paste a Flowmance section into Webflow or Framer so its animation, fonts and layout survive, and fix it when they don't. Use this whenever the user pastes or is about to paste a Flowmance section into the Webflow Designer or a Framer project, or says things like "I pasted it and the animation is gone", "the fonts look wrong after paste", "it works in preview but not on the live site", "classes got renamed to 2", "the Framer component is tiny", or "how do I edit the text in the Framer component". Use it even when they only mention "a section I copied from Flowmance".
---

# Paste a Flowmance section and keep its motion

Flowmance sections come from live Webflow templates, and the paste carries more than markup: native Webflow
interactions (IX2), a small code embed that runs the template's GSAP motion, scoped hover fixes, and font names. Each
of these can be lost in a way that looks like "the animation is gone". Our real-paste tests (1,000+ sections pasted into
the Webflow Designer, published and compared with the live templates frame by frame) showed that almost every failure
comes from a handful of causes. This skill walks through them in the order they actually happen.

First, find out:
1. **Platform**: Webflow or Framer. (For code projects use `flowmance-sections-via-mcp`.)
2. **Before or after**: are they about to paste (do it right) or already pasted and something is wrong (diagnose)?
3. **What exactly is wrong**: no motion at all, some motion missing, wrong font, wrong size/spacing, broken images, the
   page won't scroll.

## Webflow: paste it right

1. **Install the fonts first.** Webflow silently drops a font family that isn't installed on the site when you paste,
   and the text falls back to Arial or the site's body font. Look up the section's fonts on its flowmance.com page (or
   with the MCP's `get_fonts`). Add Google fonts in Site settings > Fonts > Google Fonts with every weight listed. For a
   commercial font, upload the user's own licensed files. Flowmance doesn't ship font files.
2. **Copy** the section with "Copy for Webflow" on its flowmance.com page (one section per copy).
3. **Paste** in the Designer: select Body (or the section the new one should go after) in the Navigator, then Cmd/Ctrl+V.
   Paste one section at a time.
4. **Read Webflow's paste notice.** "Classes renamed ... 2" and "Interactions renamed ... 2" are normal when the site
   already has a class or interaction with that name. The section keeps its own look; leave the names alone.
   "N breakpoints added" can freeze the canvas: let it finish saving, then reload the Designer.
5. **Wait for the save before you publish or reload.** The Designer saves the paste's interactions after its elements.
   Publish too soon, or reload and choose "Leave site", and the published section has no interactions. Wait until the
   Designer shows everything saved (about 1-2 minutes for a big section), then publish.
6. **Check on the published site (staging `.webflow.io` is fine), not the canvas.** The GSAP part runs from a code embed,
   so it never plays on the canvas. The Designer's Preview can also hang on "Compiling custom code..." for reasons that
   have nothing to do with the section. The published page is the real test: load it, scroll through the section, hover
   the buttons, and check at desktop and phone widths.

Don't edit or delete the section's HTML Embed elements (they hold the motion code and hover fixes, close to Webflow's
50,000-character limit). Don't rename the section's classes until it works on the published page; some embed code
names the template's classes.

## Webflow: when something is wrong

Work down this list. Most problems are the first or second item.

| Symptom | Likely cause | Fix |
|---|---|---|
| Text in Arial / wrong font, section taller than the preview | Font not installed before paste | Install the font with all weights, then set the font family on the section's heading/body classes again (or delete the section and paste again, which is faster for big sections). |
| No motion on the published page, but fine on flowmance.com | Published before the Designer saved the interactions | In the published HTML, the moving elements have no `data-w-id`. Wait, publish again. Still missing after two publishes: delete the section, paste again, wait, publish. |
| No motion on the canvas | Expected: code-embed motion only runs when published or previewed | Check the published page. |
| Preview stuck on "Compiling custom code..." | Designer/browser issue, not the section | Publish to staging and check there. |
| Some hovers dead, the rest fine | A hover-fix embed was deleted, or classes were renamed by hand | Paste the section again; don't rename its classes. |
| Elements stay invisible | The motion code didn't run (embed removed, or custom code disabled on the site) | Check the embed exists and that site custom code is on. Free Webflow plans run it too (tested 1 Dec 2026: a section pasted into a free-workspace site kept its full motion once published). |
| The page won't scroll past the section | A full-screen section that owns the wheel (fixed slider) | It was designed as a full page on its own; use it on its own page, or pick another section. |
| Images load slowly / page jumps as they load | Pasted images point at full-size Flowmance CDN files, without responsive sizes | Replace them with the user's own images uploaded to Webflow; Webflow then makes responsive sizes. |

More detail and less common cases: `references/webflow-fixes.md`.

## Framer: paste it right

1. Get the section's **Framer link** from its flowmance.com page (or the MCP's `get_section_links`).
2. In the Framer project, **select the Desktop breakpoint first**, then paste the link onto the page (or open the link and
   copy the component). It lands at 1200 px wide. Set its width to Fill so it follows the page.
3. **Edit in the right panel, not in code.** Every section has labelled property controls: brand name, headings, body
   text, buttons and links, images, video and poster, list rows (plans, features, testimonials). An empty control shows
   the template's own value. Editing the code by hand breaks the link to the shipped component and is the most common
   cause of lost motion.
4. **Fonts**: if text shows a fallback font, add the family in Framer (Google fonts from the font picker, commercial fonts
   uploaded from the user's own licence). `get_fonts` lists each section's families: Google fonts with their link, uploaded fonts with their source and file names.
5. **Check motion in Preview or on the published site**, at Desktop, Tablet (810) and Phone (390). The canvas doesn't play
   scroll and load motion reliably.

## Framer: when something is wrong

| Symptom | Fix |
|---|---|
| Component comes in at 200 px wide | Paste it again with the Desktop breakpoint selected, or set its width to Fill. |
| No motion on the canvas | Expected; check Preview. |
| No motion in Preview | The component was edited or detached; paste a fresh copy from the link and redo the text in the panel. |
| A save error on an old copy ("Invalid Context") | Delete it and paste the current link: links are refreshed when a section is updated. |
| A full-screen image or menu appears over other sections | Hide the section to confirm it's the cause, then tell Flowmance support which section (it's a bug on our side). |

## Guardrails

- **Licence.** A section is used under the user's plan: a free section with a free account covers one end product, All
  Access and Lifetime cover unlimited personal and client projects. Never resell, redistribute or re-share the copied
  section or Framer link (a public remix, a UI kit, a marketplace template). Licence wording for Sections: (confirm with
  Build).
- **Attribution and notices.** Flowmance doesn't require a credit. Keep the comments and notices inside the embeds and
  the font licences; don't strip a notice a licence requires.
- **Don't publish someone's production site to test.** Publish to the `.webflow.io` staging address, or a test site,
  unless the user says to publish live.
- **Rate limits** apply when you fetch links or fonts through the MCP (60 calls a minute, a daily cap on
  `get_section_links`). Fetch once, reuse the answer.

## Example

User: "Pasted the Noah 04 awards section into Webflow, published, the rows don't animate and the titles are in Arial."

1. Fonts: `get_fonts noah-04` -> Big Shoulders Display (Google). Not installed on their site: install it with the
   listed weights, then re-set the family on the title class.
2. Motion: published HTML shows the award rows without `data-w-id`, so it was published before the save. Wait for the
   save, publish again, reload staging: rows fade and slide in on scroll and the hover works.
3. Report both causes in one line each, and that renamed "2" classes are fine to keep.
