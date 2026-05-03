# vitonomi website

Astro static landing site for vitonomi.com. AGPL-3.0 licensed.

This repo is standalone — it has no dependencies on `@vitonomi/core` or any
other vitonomi workspace package. The main vitonomi platform lives at
`github.com/vitonomi/vitonomi`.

## Architecture

- **Framework**: Astro 5 with static output
- **Styling**: vanilla CSS (global.css), no framework
- **Pages**: index, privacy, self-hosting, coming-soon
- **SEO**: sitemap via @astrojs/sitemap, JSON-LD structured data, OG meta
- **Site config**: `src/config.ts` (canonical URLs, repo links)

## Commands

```bash
npm install
npm run dev          # dev server
npm run build        # type check + build
npm run preview      # preview built site
npm run typecheck    # astro check only
npm run format       # prettier write
npm run format:check # prettier check
```

## Code style

- Brand name is "vitonomi" (lowercase) in running text; "Vitonomi" is fine at sentence start
- Mobile-first responsive design
- Semantic HTML, accessible markup
- Named exports over default exports
- ES modules only

## Compaction instructions

When compacting, preserve: current task context and list of modified files.
