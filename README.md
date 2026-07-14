# Auric — Secure Astro Portfolio & Blog Theme

A fast, **secure-by-default** [Astro](https://astro.build) portfolio + blog theme.
Gold-on-warm-dark design (with a full light mode), an animated node-network background,
a Markdown/MDX blog with built-in **search**, RSS and tag pages — shipped with a strict
Content-Security-Policy, security headers and self-hosted fonts, and **zero third-party
tracking** out of the box (green on securityheaders.com before you touch a thing).

**🔗 Live demo:** https://auric-theme.netlify.app
**🛒 Get the theme:** https://aurictheme.gumroad.com/l/auric

Current version: **1.4.0** · Astro 7

![Auric — hero, light and dark](./preview.png)

## Features

- **Landing page** — hero, about, skills, latest posts, contact
- **Blog** — Astro content collections, tag pages, cover images, reading time, RSS & sitemap
- **Full-text search** 🔎 — [Pagefind](https://pagefind.app): a search **modal** (`Ctrl/Cmd + K`)
  and a `/search` page. Static, zero backend, and its script only loads when someone actually searches
- **Light & dark mode** 🌗 — sun/moon toggle, remembered per visitor, no flash on first paint;
  the default (`system` / `dark` / `light`) is one line in the config
- **Secure by default** 🔒 — strict CSP, hardening headers, self-hosted fonts, no analytics unless you opt in
- **AI-ready (GEO)** 🤖 — `llms.txt` + `llms-full.txt`, plus optional `tldr` / `faq` frontmatter that
  renders an "In brief" box and an FAQ accordion, and emits `FAQPage` structured data
- **One-file content** — your name, intro, skills and links live in a single config file
- **Smooth by default** — View Transitions, mobile menu, reveal-on-scroll, `prefers-reduced-motion` respected
- **Optional** — contact form (Web3Forms) + cookieless Cloudflare Web Analytics

![Auric — search modal](./preview-search.png)
![Auric — blog post](./preview-post.png)
![Auric — latest posts, light mode](./preview-latest.png)
![Auric — mobile](./preview-mobile.png)

## Recent releases

- **1.4.0** — search modal (`Ctrl/Cmd + K`), posts-only search results, mobile menu
- **1.3.x** — full-text search, tag pages, `llms.txt`, `tldr` / `faq` frontmatter
- **1.2.0** — light mode

## Tech

Astro 7 · MDX · Pagefind · RSS · Sitemap · self-hosted fonts (SIL OFL)

## Deploy

Any static host. Cloudflare / Netlify recommended (the included `_headers` applies the
security headers automatically).

## License

Commercial theme. A purchase grants use on **unlimited** personal and client websites;
**no resale or redistribution** of the theme itself. Full terms are included with the
download.

---
ℹ️ This repository is the **showcase / landing page** for the Auric theme.
The full source code is delivered upon purchase on [Gumroad](https://aurictheme.gumroad.com/l/auric).
