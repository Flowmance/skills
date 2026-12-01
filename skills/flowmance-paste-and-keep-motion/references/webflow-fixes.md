# Webflow paste: the less common cases

From Flowmance's real-paste test runs (every section pasted into the Designer, published to staging and compared with the
live template). Read this when the table in SKILL.md didn't solve it.

## How to tell what a published section is missing
Open the published page, then in the browser console:

```js
const root = document.querySelector('[data-fm-section]');           // or pick the right one by id
root.getAttribute('data-fm-section');                                // which section
root.querySelectorAll('[data-w-id]').length;                         // 0 = IX2 interactions not published
root.querySelectorAll('.w-embed script, .w-embed style').length;     // 0 = the motion/hover embeds are gone
getComputedStyle(root.querySelector('h1,h2')).fontFamily;            // fallback font = font step missed
```

- `data-w-id` count 0 while the section has hover/scroll motion: publish again after the save (see SKILL.md step 5).
- Embeds 0: they were deleted. Paste the section again.
- Console errors that mention elements "not found" are usually harmless: the template's script looks for parts of the
  page that aren't in this section.

## Classes renamed "x 2"
Webflow renames a class on a second paste even when its definition is identical. The renamed class gets the same native
styles, so the look holds. Embed code in Flowmance pastes targets template classes in a way that survives this. Don't
"clean it up" by merging classes by hand: you can merge a section's styles into a different section's.

## Hover effects driven by CSS variables
Some templates change a CSS variable on hover (button themes, press depth). A paste stores styles with variables
resolved, so Flowmance adds a small `<style data-fm-vs>` embed that restores those hovers. If a button's hover stopped
working after edits, check that this embed still exists.

## Very big sites
The Designer slows down as many sections are pasted (load times of minutes after several hundred). For a large build,
paste into the real project page by page, and use Style manager > "Clean up" for unused styles at the end, on a site you
own.

## Interactions that point at another section
A few template interactions were designed on one section and reused in another. Flowmance pastes keep them working on
their own trigger element. If you copy a single element out of a section into another layout, its interaction may need
re-targeting in the Interactions panel.

## Loading order note
On the live template, Webflow's engine loads before the page renders; in a paste the embed motion starts a moment after
load. An intro may start about 0.2 s later than on the live template. That's expected, not a bug.
