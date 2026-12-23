# Amiearth

Amiearth is the personal blog of Sutthiphong Nuanma (Earth), a software developer in Chiang Rai, Thailand. He writes Thai essays about using AI in day-to-day software work as a developer, PM, and product owner. Recent posts look at coding agents, requirements, review, and where a person still has to own the decision. Older posts cover JavaScript, Git, databases, and other programming notes.

The live site is [https://www.amiearth.com/](https://www.amiearth.com/). `https://amiearth.com` redirects there.

## Who writes it

Sutthiphong Nuanma publishes as Earth / Amiearth. He is a full-stack developer based in Chiang Rai. On the blog he writes from the combined view of developer, PM, and PO, including work with junior teams.

- Website: [https://www.amiearth.com/](https://www.amiearth.com/)
- GitHub: [@earth774](https://github.com/earth774)
- X: [@1amiearth](https://x.com/1amiearth)
- About page: [https://www.amiearth.com/about](https://www.amiearth.com/about)
- Email: [sutthiphongnuanma@gmail.com](mailto:sutthiphongnuanma@gmail.com)

## What the site contains

- Home (`/`) introduces Earth, the latest article, recent posts, and a few selected projects.
- Blog (`/blog`) lists posts with search, year filters, and pagination. Each post is a Markdown article with reading time, tags, previous/next links, and an optional listen control that uses the browser speech API.
- Projects (`/project`) lists tools, products, and npm packages from Markdown files in `src/content/projects/`.
- About (`/about`) covers background, experience, skills, and contact.

The repository currently holds 82 posts under `src/content/posts/` and 12 project entries under `src/content/projects/`.

## Features

- Markdown posts with YAML frontmatter, loaded by `getAllPosts` in `src/lib/posts.ts`
- Blog index search, year filter, and client-side pagination
- RSS feed at `/feed.xml` (also `/rss`)
- XML sitemap and `robots.txt`
- Per-page metadata, Open Graph tags, Twitter cards, and JSON-LD
- Image optimization with WebP and AVIF
- Light and dark colors via `prefers-color-scheme`
- Web app manifest and a service worker
- Google Analytics, Google AdSense, and Vercel Speed Insights

## Stack

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS
- Markdown with `gray-matter` and `markdown-to-jsx`
- RSS via the `rss` package
- Hosted on Vercel, with Cloudflare in front of the live domain

## Run locally

Next.js 16 needs Node.js 20.9 or later.

```bash
git clone https://github.com/earth774/next-blog.git
cd next-blog
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Other scripts:

```bash
npm run build
npm start
npm run lint
```

`NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION` is optional. If it is unset, the layout uses the site verification value already in the code.

## Add a post

1. Create `src/content/posts/<slug>/<slug>.md`.
2. Add frontmatter and the article body:

```markdown
---
title: "Post title"
date: "2026-01-01"
excerpt: "Short summary"
author: "Sutthiphong Nuanma"
image: "/images/posts/<slug>.webp"
tags:
  - AI
---

Article body in Markdown.
```

3. Put cover images in `public/images/posts/`. If `image` is omitted, the loader looks for an image in `public/images/posts/<slug>/`.

## Add a project

Create a Markdown file in `src/content/projects/` with frontmatter:

```markdown
---
title: "Project name"
description: "Project description"
link: "https://example.com"
date: "2026-01-01"
status: "active"
icon: "project"
category: "project"
---
```

`status` is `active`, `maintenance`, or `closed`. `category` is `project`, `npm`, or `wordpress`.

## Project layout

```
next-blog/
├── src/
│   ├── app/                 # App Router pages, feed, sitemap, robots
│   ├── content/
│   │   ├── posts/           # One folder per post
│   │   └── projects/        # One Markdown file per project
│   └── lib/                 # Post, project, and metadata helpers
├── public/                  # Static assets, manifest, service worker
└── package.json
```

## Deploy

The production site runs on Vercel. A push to `main` is the usual deploy path. Build with `npm run build`. The Next.js output directory is `.next`.
