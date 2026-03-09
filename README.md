# causemiq-posts

Markdown content repository for the `causemiq` Astro publication site.

## Structure

- `posts/`: published Markdown articles
- `assets/`: post-specific images and media

## Frontmatter

Each file in `posts/` should use this shape:

```md
---
title: "Why Causemiq Exists"
description: "Founding note for the publication."
pubDate: "2026-03-01"
updatedDate: "2026-03-04"
heroImage: "https://raw.githubusercontent.com/aryaneelshivam/causemiq-posts/main/assets/why-causemiq-exists/hero.svg"
tags:
  - Media
  - Essays
author: "Causemiq Editorial"
draft: false
canonicalURL: "https://causemiq.com/blog/why-causemiq-exists/"
---

Your article body starts here.
```

## Notes

- Keep filenames slug-friendly. The Astro site derives the post slug from the filename.
- Use raw or public URLs for `heroImage`.
- Set `draft: true` to keep a post out of production builds.
