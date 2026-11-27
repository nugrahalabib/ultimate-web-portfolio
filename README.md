<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="100%" alt="Portfolio 1.0. The first nugrahalabib.com: a Next.js site with a 3D hero, a bento grid and a self-hosted Directus CMS."></picture>

<p align="center"><a href="#getting-started">Getting started</a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a></p>

## Overview

Portfolio 1.0 is the first version of nugrahalabib.com. It introduced Nugraha Labib Mujaddid (Nugi) through a 3D hero, a bento grid of what he does, a journey timeline, a project archive, a blog and a link-in-bio page. Every text, image and SEO field was edited in a self-hosted Directus CMS.

It served the domain until 26 September 2026, when it was retired and the domain moved to Portfolio 3.0. The code stays public as the first step of the lineage, not as an abandoned project.

**Three generations of nugrahalabib.com.** 1.0, this repository: Next.js 16 and Directus. [2.0, Web-Portfolio](https://github.com/nugrahalabib/Web-Portfolio): a static React and Vite single page with every word in one typed file. [3.0, web-portfolio-3.0](https://github.com/nugrahalabib/web-portfolio-3.0): the live site at [nugrahalabib.com](https://nugrahalabib.com), prerendered to static HTML and edited in a self-hosted Payload CMS.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/features-dark.svg"><img src="docs/readme/features-light.svg" width="100%" alt="What Portfolio 1.0 does: 3D hero background, Bento grid of roles, Project archive, Journey timeline, Blog with highlights, Link-in-bio page, Everything in Directus, SEO basics."></picture>

## Why it exists

Portfolio 1.0 was the first personal site of Nugraha Labib Mujaddid at nugrahalabib.com. It gathered his roles, journey, projects and writing in one dark, 3D-themed site and let him change every text and image from a CMS instead of code. It served the domain until 26 September 2026 and is kept public as the first generation of the site.

The goal was one address that explains what he does across AI, business and architecture, and that he can keep up to date himself without touching code.

Generation 1.0 answered with a headless CMS: every section, project, journey entry, SEO field and link was a Directus record. The trade-off was that pages were rendered on each request from the CMS, which later generations replaced with prerendered static pages.

| Who | What they do with it |
| --- | --- |
| **Visitors** | Recruiters, partners and followers who read the roles, journey and projects and open the link page from social media. |
| **Owner** | Edits all text, images, SEO and links in the Directus admin without touching code. |

## Tour

### 1. Home

A full-screen hero with a 3D sphere over a star field, then What I Do as a bento grid of roles, a journey teaser, testimonials and the latest writing.

- React Three Fiber scene that follows the pointer
- Bento cards with their own icon, pattern and link
- All headings and texts come from the global record in Directus

<img src="docs/readme/screens/01-home-3d-hero.jpg" width="100%" alt="The hero with the 3D sphere.">

<sub>The hero with the 3D sphere.</sub>

<p><img src="docs/readme/screens/02-what-i-do.jpg" width="49%" alt="What I Do as a bento grid (one card masked)."> <img src="docs/readme/screens/03-journey-teaser.jpg" width="49%" alt="The journey teaser on the home page."></p>

<sub>Left: What I Do as a bento grid (one card masked). · Right: The journey teaser on the home page.</sub>

### 2. Projects

A searchable archive with filters by type and year, and a page per project with its own title, description, canonical address and JSON-LD.

- Categories: AI and engineering, content and business, architecture and design, website
- Project pages read SEO fields straight from the CMS

<img src="docs/readme/screens/04-projects.jpg" width="100%" alt="The project archive with search and filters (one card masked).">

<sub>The project archive with search and filters (one card masked).</sub>

<p><img src="docs/readme/screens/05-project-page.jpg" width="100%" alt="A project page."></p>

<sub>A project page.</sub>

### 3. Journey

The Blueprint page lists experience, ventures, education, certifications and organisations along a timeline, with a table of contents that follows the scroll.

- Journey items grouped by type
- JSON-LD on the journey page

<img src="docs/readme/screens/06-journey-page.jpg" width="100%" alt="The Blueprint page with its table of contents.">

<sub>The Blueprint page with its table of contents.</sub>

<p><img src="docs/readme/screens/07-journey-ventures.jpg" width="100%" alt="Further down: content work and the ventures section."></p>

<sub>Further down: content work and the ventures section.</sub>

### 4. Link in bio and phone

A neo-brutalist /linkbio page for visitors from social media, and a layout that collapses to one column on phones.

- Link sections and links edited in the CMS
- Same 3D hero on phones

<img src="docs/readme/screens/08-linkbio.jpg" width="100%" alt="The link-in-bio page.">

<sub>The link-in-bio page.</sub>

<p><img src="docs/readme/screens/09-phone-home.jpg" width="100%" alt="The home page at phone width."></p>

<sub>The home page at phone width.</sub>

## How it is built

A Next.js 16 App Router project. Pages are server components that call Directus through the Directus SDK on each request (home, projects and blog are marked force-dynamic; the link page revalidates every 60 seconds). src/lib/directus.ts holds the typed schema of the 15 collections the site reads.

Directus 10.10 runs in Docker with SQLite and an uploads folder; images are served from its asset API. The CMS schema was built step by step with small scripts against the Directus API (scripts/ and setup-cms.mjs), and no full schema export is kept in the repository.

Production used docker-compose.prod.yml: the standalone Next.js server, built by a multi-stage Node 20 Alpine Dockerfile, next to Directus, behind a reverse proxy.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img src="docs/readme/architecture-light.svg" width="100%" alt="How Portfolio 1.0 is built."></picture>

### Decisions

| Decision | Why |
| --- | --- |
| Headless CMS for everything | The owner could change any text, link or SEO field without a deploy. |
| Render on request | Edits appeared on the next page load; generation 3.0 later moved to prerendered pages for speed and resilience. |
| SQLite inside Directus | A personal site does not need a separate database server. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stack-dark.svg"><img src="docs/readme/stack-light.svg" width="100%" alt="Portfolio 1.0 stack."></picture>

### Highlights

- Pages are server components that read Directus on each request, so an edit in the CMS shows up on the next page load without a rebuild.
- The sphere follows the pointer through a spring with stiffness and damping, which gives it the jelly feel.
- Every project and post page builds its own title, description, canonical URL and JSON-LD from CMS fields.
- The production image is a multi-stage Node 20 Alpine build of the standalone output that runs as a non-root user.

## Getting started

This is generation 1.0 of nugrahalabib.com, retired on 26 September 2026. The live site is now
[web-portfolio-3.0](https://github.com/nugrahalabib/web-portfolio-3.0). The steps below still work for studying the
code, with one limit: the Directus schema is not exported in this repository, so a new CMS starts empty.

## Requirements

- Node.js 20 or newer (the Docker image uses `node:20-alpine`)
- Docker with Compose, for Directus

## 1. Start the CMS

```bash
docker compose up -d      # Directus 10.10 on http://localhost:8055, SQLite in directus/database/
```

`docker-compose.yml` contains only the Directus service. Its `KEY`, `SECRET` and admin password are placeholder values
written in the file: replace them with your own random values before you start it. `.env` is not read by this compose
file.

The site reads 15 collections: `global`, `seo`, `projects`, `posts`, `project_categories`, `blog_categories`,
`blog_highlights`, `journey_items`, `timeline_entries`, `testimonials`, `showcase_items`, `footer_settings`,
`footer_socials`, `bio_settings` and `bio_links` (see the `Schema` type in `src/lib/directus.ts`). They must exist and be
readable by the Public role. The scripts in `scripts/` and `setup-cms.mjs` add fields, relations and permissions to an
existing schema; they do not create every collection from scratch. The project page, the blog list, the link page and
the sitemap filter on a `status` field, and project pages also request `tags`, so those fields must exist too.

## 2. Start the site

```bash
npm install
NEXT_PUBLIC_DIRECTUS_URL=http://localhost:8055 npm run dev    # http://localhost:3000
```

`NEXT_PUBLIC_DIRECTUS_URL` defaults to `http://localhost:8055` when it is not set.

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server on port 3000 |
| `npm run build` | Production build (standalone output) |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

## Environment variables

| Name | Used by | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_DIRECTUS_URL` | site, build argument in the Dockerfile | Address of the Directus API and assets |
| `DIRECTUS_KEY`, `DIRECTUS_SECRET` | `env.example` | Directus key and secret for your own setup |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | `env.example`, production compose | First Directus admin |

## Production (as it ran until September 2026)

`docker-compose.prod.yml` builds the site image (multi-stage `node:20-alpine`, standalone output, non-root user) and runs
it next to Directus. Replace the placeholder Directus values and the domain in the build argument before using it.

## What was verified

On 26 November 2026 the code at the last commit was run from a clean copy: `npm ci`, then `next dev` against a local
Directus 10.10 container loaded with an archived copy of the site's own CMS data (not part of this repository), with new
random keys. The screenshots come from that run. Two changes were needed in that throwaway database only: the `projects`
table had no `status` or `tags` column, which made project pages return 404, so both columns were added locally.

Corrections to the previous README: `docker compose up -d` starts only Directus, not the site; there is no `npm run cms`
script; `DEPLOY.md` does not exist; `cp env.example .env` does not configure the dev compose file; the site is no longer
live at nugrahalabib.com.

## Project structure

```text
.
├── src/
│   ├── app/                 home, projects, project page, blog, post page, journey, linkbio, sitemap, robots
│   ├── components/          3D background, bento grid, journey timeline, blog list, link page, footer
│   └── lib/directus.ts      Directus client and the typed schema of the 15 collections
├── directus/uploads/        a few CMS image files
├── scripts/                 one-off scripts that shaped the Directus schema
├── setup-cms.mjs            first schema setup script
├── Dockerfile               production image of the site
├── docker-compose.yml       Directus for local work
└── docker-compose.prod.yml  site and Directus for production
```

`src/components/JourneyClient.backup.tsx` is an unused backup file.

## License

All rights reserved. See [LICENSE](LICENSE). The words, photos and logos belong to Nugraha
Labib Mujaddid and to their respective owners.

---

<sub>Made by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib) · [nugrahalabib.com](https://nugrahalabib.com) · [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com)</sub>
