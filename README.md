# ▪ CVam Sight

A minimalist, code-forward personal blog built with [Astro](https://astro.build).  
Anthropic-inspired warm palette — parchment background, amber accents, square card layout.

**Topics:** DevOps · Security · Postgres · ML · AI · Computer Vision

---

## Quick Start

```bash
npm install
npm run dev      # → http://localhost:4321
npm run build    # Production build → dist/
npm run preview  # Preview production build
```

---

## Project Structure

```
src/
├── content/
│   └── posts/           ← Your blog posts go here (.md files)
├── components/          ← Reusable UI components
│   ├── Header.astro
│   ├── Footer.astro
│   ├── PostCard.astro
│   ├── Stats.astro
│   ├── TOC.astro
│   ├── TagCloud.astro
│   └── SectionHeader.astro
├── layouts/
│   ├── BaseLayout.astro
│   └── PostLayout.astro ← Layout used for individual posts
├── pages/
│   ├── index.astro      ← Homepage
│   ├── search.astro     ← Search page
│   ├── resources.astro  ← Resources / links page
│   ├── categories/      ← Category listing & per-category pages
│   ├── tags/            ← Tag listing & per-tag pages
│   └── posts/           ← Dynamic post routes
├── styles/
│   └── global.css       ← Global styles & design tokens
└── content.config.ts    ← Content collection schema
```

---

## Writing Blog Posts

### 1. Create a new `.md` file

Add a Markdown file inside `src/content/posts/`:

```
src/content/posts/my-first-post.md
```

You can also organize with subdirectories:

```
src/content/posts/devops/docker-deep-dive.md
src/content/posts/ml/gradient-descent-explained.md
```

### 2. Add Frontmatter

Every post **must** start with YAML frontmatter:

```yaml
---
title: "Docker Networking Deep Dive"
date: "2026-05-01"
category: "devops"
tags: ["docker", "networking", "containers"]
description: "Understanding bridge, host, and overlay networks in Docker"
draft: false
---
```

| Field         | Required | Type       | Description                                      |
|---------------|----------|------------|--------------------------------------------------|
| `title`       | ✅       | `string`   | Post title                                       |
| `date`        | ✅       | `string`   | Publication date (`YYYY-MM-DD`)                  |
| `category`    | ✅       | `enum`     | One of the valid categories (see below)          |
| `tags`        | ❌       | `string[]` | List of tags for the post                        |
| `description` | ❌       | `string`   | Short excerpt shown on cards                     |
| `image`       | ❌       | `string`   | Hero image path (e.g. `/images/my-image.png`)    |
| `draft`       | ❌       | `boolean`  | Set `true` to hide from listings (default: false)|

### 3. Valid Categories

| Category   | Slug       | Use for                                      |
|------------|------------|----------------------------------------------|
| DevOps     | `devops`   | CI/CD, containers, IaC, cloud, infrastructure|
| Security   | `security` | AppSec, threat modeling, hardening, CTFs      |
| Postgres   | `postgres` | Query tuning, internals, extensions, PL/pgSQL|
| ML         | `ml`       | Machine learning, deep learning, optimization|
| AI         | `ai`       | LLMs, agents, applied AI, prompt engineering |
| CV         | `cv`       | Computer vision, image processing, OpenCV    |
| Misc       | `misc`     | Everything else                              |

To **add a new category**, edit `src/content.config.ts`:

```ts
// Change this line:
category: z.enum(['devops', 'security', 'postgres', 'ml', 'ai', 'cv', 'misc']),

// To (example — adding "cloud"):
category: z.enum(['devops', 'security', 'postgres', 'ml', 'ai', 'cv', 'misc', 'cloud']),
```

Then add the category to the display lists in:
- `src/pages/index.astro` — the `categories` array
- `src/pages/categories/index.astro` — the `categories` array

---

## Full Post Example

```markdown
---
title: "Understanding Gradient Descent"
date: "2026-05-01"
category: "ml"
tags: ["optimization", "calculus", "neural-networks"]
description: "From vanilla GD to Adam — a visual walkthrough"
---

## The Core Idea

Gradient descent minimizes a loss function by iteratively moving in the
direction of steepest descent.

The update rule:

$$
\theta_{t+1} = \theta_t - \eta \nabla L(\theta_t)
$$

Where $\eta$ is the learning rate.

## Code Example

```python
def gradient_descent(f, grad_f, x0, lr=0.01, steps=100):
    x = x0
    for _ in range(steps):
        x = x - lr * grad_f(x)
    return x
\```

## Key Variants

| Method | Advantage | When to use |
|--------|-----------|-------------|
| SGD    | Simple    | Convex problems |
| Adam   | Adaptive  | Deep learning |
| LBFGS  | 2nd order | Small models |

> **Note:** Adam is usually a safe default for most deep learning tasks.
```

---

## Features

- **Syntax highlighting** — Shiki with `github-light` theme, all major languages
- **KaTeX math** — inline `$...$` and display `$$...$$` blocks
- **Table of contents** — auto-generated sidebar on long posts (3+ headings)
- **Reading time & word count** — computed automatically from post body
- **Client-side search** — instant filtering across title, description, tags, category
- **Tags & categories** — auto-generated archive pages with post counts
- **Responsive** — mobile-first, works on all screen sizes
- **RSS feed** — available at `/rss.xml` (requires `@astrojs/rss` setup)

---

## Design Tokens

The color palette lives in `src/styles/global.css`:

```css
:root {
  --color-bg:           #FAF6F0;   /* Warm parchment */
  --color-surface:      #F0E9DF;   /* Card backgrounds */
  --color-border:       #E0D6C8;   /* Borders */
  --color-text:         #1A1815;   /* Primary text */
  --color-muted:        #6B6560;   /* Secondary text */
  --color-accent:       #D4A27C;   /* Amber accent */
  --color-accent-hover: #C4915A;   /* Darker accent */
  --color-accent-light: #F5E6D3;   /* Light accent bg */
}
```

**Font stack:** Inter (sans) · Source Serif 4 (headings) · JetBrains Mono (code)

---

## Adding Resources

Edit the `resources` array in `src/pages/resources.astro`:

```js
{
  section: 'New Section',
  links: [
    { title: 'Example', url: 'https://example.com', desc: 'Description' },
  ],
},
```

---

## Deployment

Astro builds to static files. Deploy anywhere:

```bash
npm run build   # outputs to dist/
```

Works with: Vercel, Netlify, Cloudflare Pages, GitHub Pages, any static host.

---

## License

Personal project. Use as inspiration.
