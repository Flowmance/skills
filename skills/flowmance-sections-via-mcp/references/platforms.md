# Placing a section, per platform

Read only the part for the user's framework. In every case: keep `data-fm-section`, the class prefix, the CSS file and
the header comment as shipped.

## Plain HTML
- File: `NN-name.html` (a block to paste into a page) and, for reference, `NN-name.page.html` (the same section on a full
  page).
- Paste the whole block, including the font `<link>` and `<style data-fm-css="...">`, where the section should appear in
  `<body>`. Several sections on one page are fine: the loader runs once per page and boots each section.
- The Webflow interaction engine ships as `js/flowmance-webflow.js`. Keep it next to the page, or set
  `window.FMS_WF_SRC = "/path/to/flowmance-webflow.js"` before the section if you put it elsewhere.
- jQuery and GSAP load from a CDN once per page when the section needs them. A strict Content-Security-Policy must allow
  these hosts: script-src `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `unpkg.com`,
  `d3e54v103j8qbb.cloudfront.net`, `cdn.prod.website-files.com` (plus `'unsafe-inline'` or hashes for the section's inline
  scripts); style-src/font-src `fonts.googleapis.com`, `fonts.gstatic.com`, `webflow-files-prod.global.ssl.fastly.net`,
  `cdn.prod.website-files.com`; img-src/media-src `cdn.prod.website-files.com`, `webflow-files-prod.global.ssl.fastly.net`.

## React / Next.js
- Files: `NN-name/Section.tsx` (`"use client"`) and `NN-name/section.css`, plus the shared runtime module the header comment
  names (e.g. `../webflow-runtime.ts`). Keep that relative path, or update the import if you move it.
- The component boots motion in `useEffect` and stops it on unmount, so client-side route changes are safe.
- App Router: the component is a client component; import it from a server `page.tsx` as is. Pages Router: import
  normally.
- Fonts: see SKILL.md step 6. Keep `section.css` imported in the component; don't move it into a CSS module (that
  renames classes and breaks the interaction data).
- Images load from Flowmance's CDN with plain `<img>`. If the user later wants `next/image`, add the CDN host to
  `images.remotePatterns` first.

## Astro
- File: `NN-name.astro`. It carries the font `<link>`, the markup and an inline loader.
- Put it in `src/components/flowmance/` and use it in a page like any component. Leave its inline scripts alone; don't
  add `is:inline` or remove it, and don't convert the scripts to a hoisted module.
- If the project uses view transitions (`<ClientRouter />`), test a navigation away and back: the section should play
  again.

## Several sections on one page
- One runtime and one engine per page is enough; each section brings its own CSS scoped to its id.
- Sections from the same template share class names but each is scoped, so they don't clash.
- Some sections were designed full-screen (fixed sliders, preloaders, full-page wheel effects). When `get_section` returns a
  `fit` note ("Best used as a full page"), tell the user before placing it among other sections; `search_sections` marks
  these with `full_page_only: true`.
