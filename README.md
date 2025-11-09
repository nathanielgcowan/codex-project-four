# Next.js JavaScript Blog (minimal scaffold)

This is a minimal Next.js blog scaffold using JavaScript and Markdown posts.

Quick start

```bash
# from the project root
npm install
npm run dev
```

Pages
- `/` - homepage
- `/posts` - posts index
- `/posts/[slug]` - individual posts (rendered from `posts/*.md`)

Notes
- Markdown parsing uses `gray-matter` and `remark` + `remark-html`.
- Posts live in the `posts/` folder as Markdown files.

You can add more posts by creating `posts/your-post.md` with frontmatter:

```
---
title: "My post title"
date: "2025-11-08"
---

Post content in Markdown.
```
# codex-project-four
