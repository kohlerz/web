# kohlerz.com

Portfolio and project blog, built with [Astro](https://astro.build).

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
```

## Adding a project

Create `src/content/projects/<slug>.md` (or `.mdx`):

```md
---
title: "My Project"
date: 2026-03-01
summary: "One sentence shown on the project card."
tags: [Robotics, Electronics]
cover: ../../assets/myproject/cover.jpg
coverAlt: "What the cover photo shows"
draft: false
---
Body text. Images: ![alt](../../assets/myproject/photo.jpg)
```

Put photos in `src/assets/<project>/`. They are resized and converted to WebP at build time and also appear on `/photos`.
New tags automatically become filter chips on the home page.

## 3D models

Use an `.mdx` post, drop a `.glb` into `public/models/`, then:

```mdx
import ModelViewer from '../../components/ModelViewer.astro';
<ModelViewer src="/models/part.glb" alt="CAD of the part" />
```
