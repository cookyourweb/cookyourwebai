# CookYourWebAI

**Applied AI and automation agency website** · live at [cookyourwebai.es](https://cookyourwebai.es)

[![tests](https://github.com/cookyourweb/cookyourwebai/actions/workflows/tests.yml/badge.svg)](https://github.com/cookyourweb/cookyourwebai/actions/workflows/tests.yml)
![React](https://img.shields.io/badge/React-TypeScript-3178c6)
![Vite](https://img.shields.io/badge/Vite-Tailwind-646cff)

The public site of CookYourWebAI: four service pages (business automation, AI funnels, AI avatars
and AI transformation consulting), a contact flow that sends leads to an automation workflow, and
the legal pages (privacy, cookies, legal notice and unsubscribe).

## What is worth looking at

- **Prerendered pages for SEO.** Each route is rendered to static HTML at build time, and CI checks
  it (`npm run verify:prerender`).
- **Discoverable by search engines and AI assistants.** The sitemap, `llms.txt` and the IndexNow key
  are generated from the same service data, so they never drift apart.
- **One source for the services.** The service pages, the sitemap and `llms.txt` all read
  `src/lib/servicios.ts`.
- **Tested.** Vitest with Testing Library; CI runs the tests, the build and the prerender check on
  every push.

## Stack

React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router · Vitest · Vercel

## Run it locally

```bash
npm ci
npm run dev      # development server
npm test         # tests
npm run build    # production build with prerendering
```

## Creator

Designed, built and maintained by **Verónica Serna Pérez**
([cookyourwebai.es](https://cookyourwebai.es) ·
[LinkedIn](https://www.linkedin.com/in/veronica4web)).

Also by her: [cv-server](https://github.com/cookyourweb/cv-server), the engine of an AI
job-search copilot, and its [panel](https://github.com/cookyourweb/panel-empleo).

© 2026 Verónica Serna Pérez. All rights reserved.
