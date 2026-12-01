---
name: flowmance-webflow-to-code
description: Convert Webflow interactions (classic IX2 and the newer GSAP-based IX3) into plain GSAP + ScrollTrigger code for a Webflow code export or a rebuild in HTML, React/Next.js or Astro, so the motion matches the Webflow original frame for frame, without Webflow's engine or jQuery. Use this whenever the user wants to "convert this Webflow animation to code", "move my Webflow site to Next.js/Astro and keep the animations", "my exported Webflow site lost its interactions", "replace webflow.js with GSAP", or asks how a Webflow scroll/hover/load/mouse-move interaction maps to GSAP. Pairs with the official GSAP skills.
---

# Webflow interactions to GSAP code

Webflow's interactions look simple in the panel, but the published engine does a lot quietly: it clamps scroll
triggers, sets start states before paint, splits text in a particular way, keeps "play once" from reversing, and decides
what a scrubbed animation shows when the page is too short to finish it. A naive port gets most of the motion and still
"feels wrong". These rules come from building Flowmance's own runtime, which runs the motion of 1,000+ sections cut from
Webflow templates in HTML, Next.js, Astro and Framer, and was checked frame by frame against the live Webflow sites.

**If the source is a Flowmance section or template**, you may not need this: the Flowmance code downloads (and the MCP's
`get_section`) already ship with the motion running. Use `flowmance-sections-via-mcp`. Use this skill to convert your own
Webflow site, or when you want pure GSAP without the Webflow engine.

## 1. Inventory the interactions

Get the facts before writing code. Sources, best first:
1. **The Webflow project** (the user's Designer, or the Webflow MCP if connected): per element, the trigger, the
   animation (action list or IX3 timeline), its targets, and its settings.
2. **A code export / the published page**: classic IX2 data is the JSON passed to `Webflow.require('ix2').init(...)` in
   `webflow.js` (`events` = triggers, `actionLists` = animations). Published elements carry a `data-w-id` that the
   events point at. IX3 data lives in the site's JS chunks; its format is not documented, so read the panel where you
   can.
3. **Watching the live page**: frames at load 0 / 0.5 / 1 / 3 s, while scrolling through each section, and on hover.
   This is also your comparison baseline for step 6.

Write a short table before coding: element (selector) · trigger · targets · properties from → to · duration · delay ·
easing · once / repeat / scrub. The table makes gaps visible early.

## 2. Map triggers and actions

Full tables with code templates: `references/mapping.md`. The common ones:

| Webflow | GSAP |
|---|---|
| Page load (page start / finish) | a timeline started on load (or after fonts, see rules below) |
| Scroll into view | `ScrollTrigger` with `onEnter` playing a tween; "play once" = no reverse |
| While scrolling in view (keyframes 0-100%) | a timeline with `scrub`, keyframes placed by their % positions |
| Page scrolled | a `ScrollTrigger` on the whole page with `scrub` |
| Mouse click (first / second click) | a click handler toggling `play()` / `reverse()` or two timelines |
| Hover in / out | `mouseenter` / `mouseleave` (pointer devices only via `matchMedia("(hover: hover)")`) |
| Mouse move in viewport / over element | `gsap.quickTo` per property, mapping pointer position to the keyframe range |
| Move / scale / rotate / skew, opacity, size, colour, filter | the matching GSAP properties (`x`, `y`, `scale`, `rotation`, `opacity`, `width`, `backgroundColor`, `filter`) |
| Durations / delays in ms (IX2) | seconds in GSAP |

## 3. Reproduce Webflow's behaviour (the rules that make it match)

1. **Start states before first paint.** Webflow applies "initial state" steps before the page shows. In code, put the
   start state in CSS keyed by a class you set in `<head>` (e.g. `html.js-motion .hero-title { opacity: 0 }`), and let
   your script remove the hiding by setting a ready attribute when it starts. Make that hiding end on its own if the
   script fails (a timeout or a `noscript` path). A hide rule that only your script can lift is how elements stay
   invisible forever (we saw it when a bundler moved the style but not the script).
2. **Only the earliest "from" state per element shows at once.** If an element has several steps, set the first one;
   don't apply every step's start state at load.
3. **Clamp scroll triggers like Webflow:** `start: "clamp(top bottom)"`, `end: "clamp(bottom top)"` (adjust the offsets
   to the interaction's settings). Without clamping, triggers near the top or bottom of the page fire at different points
   than on Webflow.
4. **"Play once" never reverses.** Use `onEnter: () => tl.play()` with `once: true`, not `toggleActions` with a reverse.
5. **Scrubbed animations on short pages:** if the page can't scroll far enough to reach the trigger's end, Webflow keeps
   the START state; if the section has already scrolled past when the page loads, it shows the END state. Set the
   timeline's progress explicitly in those cases instead of trusting the default.
6. **Refresh after layout settles.** Fonts and lazy images change heights after load and move every trigger below them.
   Call `ScrollTrigger.refresh()` after `document.fonts.ready` and after the images above the animated section load. In
   our tests a single global refresh at load could leave triggers on short pages at progress 0; refreshing your own
   triggers after the layout is final avoided it.
7. **Split text the way Webflow does.** Split each element **once**, with the union of every type its animations use
   (lines, words, chars; chars implies words), with masks where the animation reveals lines. Use GSAP's `SplitText`
   (`type: "lines,words,chars"`, `mask: "lines"`) and re-split on resize (`autoSplit`). Splitting per animation breaks
   the second animation on the same heading.
8. **Honour timeline settings:** repeat -1, yoyo and repeat delay on loops and marquees.
9. **Targets: class vs trigger element.** "Affect: class" means every element with that class (or combo class), not the
   first. "Only children / siblings of the trigger" and "Affect: trigger element" mean the element that fired. A list of
   cards with one hover interaction is one handler per card acting on its own children.
10. **Don't wait for things that aren't there.** A page-load timeline designed with a preloader should start the
   section's own steps at once if the preloader isn't on this page; keep the gaps between the section's own steps.
11. **Normalize values.** Opacity may be on a 0-100 scale in Designer-side data and 0-1 when published; GSAP wants 0-1.
   Empty axes default to 0 for move and 1 for scale. Units come with each value (px, %, vw, em): keep them.
12. **Hover by CSS variable:** if the Webflow hover only changes a CSS variable (button themes), keep it as a CSS
   `:hover` rule. It doesn't need GSAP.

## 4. Reduced motion, cleanup, performance

- Wrap everything in `gsap.matchMedia()`: under `(prefers-reduced-motion: reduce)` jump to the end states (or plain
  fades), skip scrub and parallax.
- **React / Next.js**: `useGSAP(() => {...}, { scope: ref })` from `@gsap/react` so every tween and trigger is reverted on
  unmount; register plugins once. Client component only.
- **Astro**: a `<script>` per component; with view transitions, set up on `astro:page-load` and kill triggers on
  `astro:before-swap`.
- Animate transforms and opacity, not `top`/`left`/`width`, unless the original resizes layout on purpose.
- GSAP and all its plugins (ScrollTrigger, SplitText, CustomEase...) are free to use, including commercially. Load only
  the plugins you use.

## 5. Write the code

Use the templates in `references/mapping.md`. One file per section (or per component), named after the section, with
the inventory table as a comment at the top, so the next person can check it against Webflow.

## 6. Compare side by side

Open the Webflow original and your build at the same width (1440 and 390) and check:
- load frames at 0, 0.5, 1 and 3 s (intros, start states, no flash of final content);
- scroll each section in slowly, then fast, then back up (scrub follows, play-once doesn't reverse);
- hover the main targets; click toggles; mouse-move areas;
- a short page and a reload half-way down the page (rules 5 and 6).
Note any difference and fix it, or tell the user plainly which ones you left.

## Guardrails

- **Only convert sites the user has the rights to.** Their own Webflow project, a client's with permission, or a
  template under its licence. A Flowmance template's licence (free: one end product; All Access / Lifetime: unlimited
  personal and client projects; no resale or redistribution) still applies after conversion. Converting a template to
  code doesn't make it the user's to resell or publish as a kit.
- **Keep notices.** Keep licence headers of libraries and fonts; don't strip a notice a licence requires.
- **Webflow's own engine** (`webflow.js`) is Webflow's code; the point of this skill is to replace it, not to copy it into
  another project.
- If you use the Flowmance MCP for reference sections, its rate limits apply (60 calls a minute, a daily cap on
  `get_section`).

## Example

User: "Moving our Webflow marketing site to Next.js. The hero heading reveals line by line on load, the feature cards
fade up on scroll once, and the logo strip scrolls forever."

1. Inventory from the Designer: hero H1 page-load, split lines, y 100% → 0 masked, 0.8 s, stagger 0.08, power3.out ·
   cards scroll-into-view once, y 40 → 0 + opacity 0 → 1, 0.6 s, stagger 0.1 · logos loop, x 0 → -50%, 20 s linear,
   repeat -1.
2. `Hero.tsx`: `useGSAP` + `SplitText.create(h1, { type: "lines", mask: "lines", autoSplit: true, onSplit: ... })`,
   start state set in CSS under `html.js-motion`, revealed after `document.fonts.ready`.
3. `Features.tsx`: `ScrollTrigger.batch(".card", { start: "clamp(top 85%)", once: true, onEnter: ... })`.
4. `Logos.tsx`: duplicated track, `gsap.to(track, { xPercent: -50, duration: 20, ease: "none", repeat: -1 })`.
5. `gsap.matchMedia` reduced-motion branch shows the end states. Compare at 1440 and 390 against the Webflow page.
