# Webflow interactions to GSAP: mapping tables and templates

Contents: 1. IX2 trigger ids · 2. IX2 action ids · 3. Easing names · 4. Code templates (vanilla, React/Next.js, Astro)

The ids below are the names that appear in classic IX2 data (`events[*].eventTypeId`, `actionItems[*].actionTypeId`,
`config.easing`). IX3 uses the panel's own names (trigger, timeline, actions); map them by meaning with the same tables. Check the ids against your own data; they can vary between Webflow versions.

## 1. IX2 triggers

| eventTypeId | Meaning | GSAP |
|---|---|---|
| `PAGE_START` / `PAGE_FINISH` | page starts loading / finished loading | timeline on DOMContentLoaded / `load` (and after `document.fonts.ready` for text) |
| `SCROLL_INTO_VIEW` / `SCROLL_OUT_OF_VIEW` | element enters / leaves the viewport (offset %, once or every time) | `ScrollTrigger` `onEnter` / `onLeave` (+ `onEnterBack` / `onLeaveBack` when "every time") |
| `SCROLLING_IN_VIEW` | continuous while the element is in view (keyframes 0-100, smoothing) | timeline with `scrub: <smoothing in s>`; place keyframes at their % of the timeline |
| `PAGE_SCROLL` | continuous for the whole page | `ScrollTrigger` with `trigger: document.body`, `start: 0`, `end: "max"`, `scrub` |
| `MOUSE_CLICK` / `MOUSE_SECOND_CLICK` | first / second click on the element | click handler alternating two timelines (or `play()` / `reverse()`) |
| `MOUSE_OVER` / `MOUSE_OUT` (hover) | pointer enters / leaves | `mouseenter` / `mouseleave`; pointer devices only |
| `MOUSE_MOVE` | pointer position over the element (continuous, x/y keyframes) | `gsap.quickTo` per property, input = pointer offset in the element 0-1 |
| `MOUSE_MOVE_IN_VIEWPORT` | pointer position in the viewport | same, input = pointer position in the window 0-1 |
| `TAB_ACTIVE` / `TAB_INACTIVE`, `NAVBAR_OPEN` / `NAVBAR_CLOSE`, `DROPDOWN_OPEN` / `DROPDOWN_CLOSE`, `SLIDER_ACTIVE` | component states | run the timeline from your own tab / menu / dropdown / slider code |

Preset effects (fade in, slide in from bottom, grow, flip...) chosen from the trigger's dropdown are just short timelines
(opacity + a 100 px or 100% move, ~0.5-1 s); rebuild them as such.

## 2. IX2 actions

| actionTypeId | GSAP properties |
|---|---|
| `TRANSFORM_MOVE` | `x`, `y`, `z` (keep units: px, %, vw, vh, em) |
| `TRANSFORM_SCALE` | `scaleX`, `scaleY` (empty axis = 1) |
| `TRANSFORM_ROTATE` | `rotationX`, `rotationY`, `rotation` (deg) |
| `TRANSFORM_SKEW` | `skewX`, `skewY` |
| `STYLE_OPACITY` | `opacity` (normalize 0-100 to 0-1) |
| `STYLE_SIZE` | `width`, `height` (`auto` → measure, or animate `max-height`) |
| `STYLE_FILTER` | `filter: "blur(…) …"` |
| `STYLE_BACKGROUND_COLOR`, `STYLE_TEXT_COLOR`, `STYLE_BORDER` | `backgroundColor`, `color`, `borderColor` |
| `GENERAL_DISPLAY` | `display` via `tl.set()` at that point |
| `PLUGIN_LOTTIE` | the Lottie player's progress (`anim.goToAndStop(frame, true)` inside a scrubbed tween) |
| `GENERAL_START_ACTION` | play another timeline at that point (`tl.add(other.play(), t)`) |

Each action item has `config.delay`, `config.duration` (ms), `config.easing` and a `target` (by element id, class
selector, or "trigger element" / its children / siblings). Group items with the same start (`actionItemGroups`) at the
same timeline position.

## 3. Easing names

| Webflow | GSAP |
|---|---|
| `linear` | `"none"` |
| `ease` / `easeIn` / `easeOut` / `easeInOut` (CSS keywords) | exact: `CustomEase.create("ease", ".25,.1,.25,1")` etc.; close: `power1.inOut` / `power1.in` / `power1.out` / `power1.inOut` |
| `inQuad` / `outQuad` / `inOutQuad` | `power1.in` / `.out` / `.inOut` |
| `inCubic` ... | `power2.*` |
| `inQuart` ... | `power3.*` |
| `inQuint` ... | `power4.*` |
| `inSine`, `inExpo`, `inCirc` ... | `sine.*`, `expo.*`, `circ.*` |
| `inBack`, `outBack`, `inOutBack` | `back.*` |
| `outBounce` ..., `outElastic` ... | `bounce.*`, `elastic.*` |
| custom cubic-bezier | `CustomEase.create("name", "x1,y1,x2,y2")` |

## 4. Templates

### Vanilla (HTML export)
```html
<script>document.documentElement.classList.add('js-motion')</script>
<style>
  html.js-motion:not([data-motion-ready]) [data-anim="fade-up"] { opacity: 0; transform: translateY(40px); }
</style>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
<script>
  // Fallback: never leave content hidden if the script fails.
  setTimeout(() => document.documentElement.setAttribute('data-motion-ready', ''), 3000);
  gsap.registerPlugin(ScrollTrigger);
  const mm = gsap.matchMedia();
  mm.add({ motion: '(prefers-reduced-motion: no-preference)', reduce: '(prefers-reduced-motion: reduce)' }, (ctx) => {
    const els = gsap.utils.toArray('[data-anim="fade-up"]');
    if (ctx.conditions.reduce) { gsap.set(els, { opacity: 1, y: 0 }); return; }
    gsap.set(els, { opacity: 0, y: 40 });
    document.documentElement.setAttribute('data-motion-ready', '');
    ScrollTrigger.batch(els, {
      start: 'clamp(top 85%)', once: true,
      onEnter: (b) => gsap.to(b, { opacity: 1, y: 0, duration: 0.6, ease: 'power2.out', stagger: 0.1 }),
    });
  });
  document.fonts.ready.then(() => ScrollTrigger.refresh());
</script>
```
(Pin an exact GSAP version in production, e.g. the one the Webflow site used.)

### React / Next.js
```tsx
"use client";
import { useRef } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { SplitText } from "gsap/SplitText";
import { useGSAP } from "@gsap/react";
gsap.registerPlugin(useGSAP, ScrollTrigger, SplitText);

export default function Hero() {
  const root = useRef<HTMLElement>(null);
  useGSAP(() => {
    const mm = gsap.matchMedia();
    mm.add("(prefers-reduced-motion: no-preference)", () => {
      document.fonts.ready.then(() => {
        SplitText.create(".hero-title", {
          type: "lines", mask: "lines", autoSplit: true,
          onSplit: (s) => gsap.from(s.lines, { yPercent: 100, duration: 0.8, stagger: 0.08, ease: "power3.out" }),
        });
      });
    });
  }, { scope: root });
  return <section ref={root}><h1 className="hero-title">…</h1></section>;
}
```

### Astro (with view transitions)
```astro
<section class="features">…</section>
<script>
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";
  gsap.registerPlugin(ScrollTrigger);
  let ctx: gsap.Context | undefined;
  document.addEventListener("astro:page-load", () => {
    ctx = gsap.context(() => {
      ScrollTrigger.batch(".features .card", {
        start: "clamp(top 85%)", once: true,
        onEnter: (b) => gsap.from(b, { opacity: 0, y: 40, duration: 0.6, stagger: 0.1, ease: "power2.out" }),
      });
    });
  });
  document.addEventListener("astro:before-swap", () => ctx?.revert());
</script>
```
