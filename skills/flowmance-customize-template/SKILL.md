---
name: flowmance-customize-template
description: Adapt a Flowmance template or section to the user's brand (colours, fonts, logo, copy, images, CMS content) in Webflow, Framer, HTML, Next.js or Astro without breaking its animations, responsive layout or CMS. Use this whenever the user wants to rebrand, restyle or "make it ours", swap the logo, change the brand colour or font, replace the demo text and photos, fill the CMS with their own content, or says the motion broke after they edited a Flowmance template, even if they just say "customize this template".
---

# Customize a Flowmance template without breaking it

Flowmance templates look expensive because of their motion and their system: colour and type variables, consistent
classes, CMS collections wired into lists and pages. Most "I changed the colour and now the animation is broken" stories
come from editing at the wrong level: per element instead of the variable, renaming a class that a script or interaction
points at, deleting a wrapper that an animation targets, or pasting a headline three times longer than the one the split
text was designed for. This skill changes things at the right level, in the right order, and checks motion as it goes.

## 0. Know what you're working with

- **Platform** (Webflow, Framer, HTML, Next.js, Astro) and **template name**. If the Flowmance MCP is connected,
  `get_template <slug>` returns the template's pages, its sections and, where it exists, its **DESIGN.md**: the colour,
  type and spacing tokens and the rules behind them. Read it first; it tells you which variables exist and what they're for.
- **Brand inputs**: logo files (SVG preferred), brand colours (hex), fonts (and whether the user has a licence for any
  commercial ones), copy, photos. Ask for what's missing; don't invent a brand.
- **Scope**: whole site, a few pages, or one section.

Work on a copy (Webflow: duplicate the site or use a staging publish; code: a branch) so the original stays as a
reference to compare motion against.

## 1. Colours: change the variables, not the elements

- **Webflow**: Variables panel (and the template's Style Guide page, if it has one). Change the brand/accent/background
  variables. Don't override colour on individual elements, which leaves the hover/active states and the other pages on
  the old colour.
- **Framer**: Colour styles in the Assets panel.
- **HTML / Next.js / Astro**: the CSS custom properties (`:root` or the template's tokens file). For a Flowmance
  *section* in code, write an override file loaded after `section.css`, scoped to the section:
  `[data-fm-section="kairon-02"] { --accent: #4F46E5; }` or a class-level override. Don't edit the shipped CSS in place;
  it makes updates and debugging harder.
- Check contrast after: body text 4.5:1, large text 3:1, against every background it sits on (including the dark
  sections and the hover states). Flag any pair that fails and propose the nearest passing shade.
- If the template has light and dark variants or sections, change both sets.

## 2. Fonts: add, assign, then re-check the motion

1. Add the font where the platform expects it (Webflow Site settings > Fonts; Framer font picker or uploaded font;
   code: `<link>`/`next/font`/`@font-face`). Only use commercial fonts the user has a licence for.
2. Assign it through the type variables or the base text styles (Body, H1-H6, and the template's named text classes),
   not element by element.
3. **Re-check headings with split-text or scroll motion.** A new font changes line breaks and heights: a heading that
   was one line becomes two, a section grows, and scroll-triggered motion starts at a different point. Look at each hero
   and big statement at desktop and phone widths and adjust size/letter-spacing so line counts stay close to the original.

## 3. Logo, copy and images

- **Logo**: replace the image/SVG in the nav and footer components (Webflow Components / Framer components / the code
  partial), so every page updates. Keep the logo's link to home and give it alt text with the brand name.
- **Copy**: replace text in place. Keep the heading levels (one H1 per page, then H2/H3 in order) even if you change the
  look. Keep lengths roughly similar for animated text (split headings, marquees, typewriters, counters); if the new copy
  is much longer, say what it will do to the motion and suggest a shorter version.
- **Images**: replace through the asset manager (Webflow) or the image control (Framer) so the element, its classes and
  its interactions stay. Match the original aspect ratio, or the cropping and parallax change. Write real alt text;
  empty alt only for decoration.
- **Video**: keep it muted and looping where the template had that, set a poster image, and keep the file small (aim
  for under ~5 MB for a hero loop).

## 4. CMS (Webflow)

- Edit and add items in the existing collections first; the Collection lists, template pages and filters are already
  wired to them.
- Don't delete or rename a field before checking where it's bound (Collection list items, the collection template page,
  conditional visibility, filters). Rename the field label if needed; changing its type or deleting it unbinds elements.
- Keep the slug field stable for items that are already published, or set up redirects.
- Delete the demo items only after the user's items are in, so lists never render empty in between.
- Image fields: upload at the size the design uses. Rich text: use the template's heading levels inside it.

## 5. What not to touch (unless you know what points at it)

- **Classes that scripts or embeds name.** Search the site's custom code (site settings, page settings, HTML embeds) or
  the code project for a class before renaming it. Webflow updates its own interactions when you rename a class, but not
  text inside custom code.
- **Wrapper elements an animation targets.** In Webflow, select the element and check the Interactions panel before
  deleting a wrapper. In code, look for `data-animate`, `data-w-id` and `data-fm-*` attributes: they are motion hooks.
- **`data-fm-section` roots and the motion embeds** in pasted Flowmance sections.
- **Interaction timing.** Change copy and colour, not easing/durations, unless the user asks; the motion was tuned to
  the original layout.

## 6. Check before you hand it back

At desktop (~1440), tablet (~810-1000) and phone (390):
- Load each page fresh: intros run, nothing stays hidden. Scroll through every section; hover buttons, cards and nav.
- Open the menu on phone; check any tabs, sliders, accordions, pricing toggles.
- No old brand colour or demo text left (search the site/project for the template's demo brand name and its accent hex).
- Contrast and alt text as above. Console clean in code projects.
- Compare one or two key sections side by side with the template's live demo, to confirm the motion still matches.

## Guardrails

- **Licence.** A free template covers one end product; All Access and Lifetime cover unlimited personal and client
  projects. Customizing doesn't change that: a rebranded template is still not something to resell, re-list on a
  marketplace or publish as a free template. Handing the finished site to a client is fine.
- **Attribution and notices.** Flowmance doesn't require a footer credit (it's welcome); removing "Designed by Flowmance"
  is fine. Keep third-party licence notices (fonts, icons, libraries) that ship with the template.
- **Fonts and images you add** must be ones the user has the rights to; demo photos in the template are for the demo
  unless the template's notes say otherwise. If unsure, replace them with the user's own images before launch; the full terms are on flowmance.com/license.
- **MCP use** (if you call `get_template`/`get_section`) follows its rate limits: fetch once and reuse.

## Example

User (Webflow, Kairon template): "Make it ours: colour #0EA5E9, font Satoshi (we have a licence), logo attached, and
swap the blog to our 6 posts."

1. `get_template kairon` -> DESIGN.md: accent variable `--accent`, text styles `heading-xl...`, blog collection fields.
2. Variables: accent -> #0EA5E9, hover shade from DESIGN.md's rule; contrast check: white text on #0EA5E9 is 2.8:1, so
   buttons use the dark text token instead (tell the user).
3. Upload Satoshi, assign through the heading/body styles; hero split heading goes from 2 to 3 lines at 390, so the hero
   size drops one step at phone.
4. Logo in the Nav and Footer components with alt "Acme".
5. Add the 6 posts to the Blog collection, then remove the demo posts; list, template page and filters still work.
6. Check all breakpoints and motion; report what changed, the contrast decision and the line-break fix.
