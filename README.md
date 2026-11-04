# Alfredo Martinez 

Personal portfolio and blog built with [Astro](https://astro.build/).

---
## Structure

```text
├── .github/
│   └── workflows/
│       └── deploy.yml          # Automated GitHub Pages deployment
├── public/                     # Static assets (favicons, social icons, images)
├── src/
│   ├── components/
│   │   └── Navbar.astro        # Sticky navigation bar with page links & social icons
│   ├── content/
│   │   └── blog/               # Markdown blog posts
│   ├── layouts/
│   │   ├── Layout.astro        # Base site layout with meta tags & fonts
│   │   └── BlogPostLayout.astro# Article layout for reading posts
│   ├── pages/
│   │   ├── index.astro         # Homepage (portfolio sections + latest posts)
│   │   └── blog/
│   │       ├── index.astro     # Blog archive listing all posts
│   │       └── [...slug].astro # Dynamic post renderer
│   ├── styles/
│   │   └── styles.css          # Design system & dark theme styling
│   └── content.config.ts       # Type-safe blog schema definition
├── astro.config.mjs            # Astro configuration
└── package.json
```
