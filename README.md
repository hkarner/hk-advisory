# HK Advisory

Source code for the HK Advisory website, a professional scientific consulting and communication site. Built with Next.js, React, TypeScript, and Tailwind CSS.

**[Visit the website](https://hk-advisory-vert.vercel.app/)**

The site demonstrates responsive web design, reusable components, and a static deployment workflow. The repository contains website source, not client research data.

## Local development

```bash
npm ci
npm run dev
```

Open `http://localhost:3000` in a browser. To check the static production export:

```bash
npm run build
```

The existing Next.js configuration exports the static site into `out/`. Use a static HTTP server to preview it locally.

## Project structure

- `app/`: pages, layouts, styles, and sitemap route.
- `components/`: shared site and navigation components.
- `public/`: images and demonstration videos.

## Maintenance

Keep dependency changes separate from content changes, and verify the static build and page navigation before deploying. Local environment files, build results, and deployment metadata should not be committed.
