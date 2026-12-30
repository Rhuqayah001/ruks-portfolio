# Rukayat Fashina portfolio

Seven static pages built with Astro. Images, icons, Inter and Manrope are served locally. No credentials or environment variables are needed.

## Local development

Use Node.js 24 and npm. From this directory, run `npm ci`, then `npm run dev -- --background`. Use `npm run dev -- status` to find the local address and `npm run dev -- stop` to close the development server.

For a production check, run `npm run build` followed by `npm run preview`. Astro generates the static site in `dist/`.

## Editing

- Edit contact links, résumé, project copy, screen order and timelines in `src/content.ts`.
- Page layouts are in `src/pages`. The three project pages share `[project].astro`.
- Shared navigation, theme, footer and contact panel live in `src/components/Layout.astro`.
- Styles are in `src/styles`. Figma exports live in `public`.

## Deployment

Use the Astro preset on Vercel with Node.js 24. Build from the repository root with `npm run build` and serve `dist`. Check the résumé and external project links in a signed-out browser whenever you change them.
