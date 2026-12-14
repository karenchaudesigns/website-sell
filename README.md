# Karen Chau Designs -- Sell (`sell.karenchaudesigns.com`)

Dedicated subdomain repository for the **Karen Chau Designs** Print & Profit commercial licensing program, membership tiers, and commercial license terms, built with Jekyll for GitHub Pages.

## Ecosystem Repositories

- **Main Site:** [`www.karenchaudesigns.com`](https://www.karenchaudesigns.com) (`karenchaudesigns/website`)
- **Learn & Tutorials:** [`learn.karenchaudesigns.com`](https://learn.karenchaudesigns.com) (`karenchaudesigns/website-learn`)
- **3D Model Catalog:** [`models.karenchaudesigns.com`](https://models.karenchaudesigns.com) (`karenchaudesigns/3d-model-catalog`)
- **Sell (Print & Profit):** [`sell.karenchaudesigns.com`](https://sell.karenchaudesigns.com) (`karenchaudesigns/website-sell`)
- **Shop:** [`shop.karenchaudesigns.com`](https://shop.karenchaudesigns.com) (`karenchaudesigns/website-shop`)
- **Blog & Studio Notes:** [`blog.karenchaudesigns.com`](https://blog.karenchaudesigns.com) (`karenchaudesigns/blog`)

---

## Repository Structure & Routes

```text
website-sell/
├── _config.yml                # Site settings + links / preview_links cross-site registry
├── _data/
│   ├── sell.yml               # Print & Profit 4-step guide, perks, authorized sellers & membership tiers
│   └── site_links.yml         # Shared social, community, 3D platform, and Ko-fi links
├── _includes/                 # Shared header, footer, link-url resolver, icons
├── _layouts/default.html      # Base HTML shell, theme bootstrap, OG/Twitter/JSON-LD, GA4
├── assets/
│   ├── css/style.css          # Shared Crisp Maker Lab design system
│   ├── css/sell.css           # Sell-specific layout styles
│   └── images/sell/           # Commercial showcase photography
├── index.html                 # Print & Profit overview & memberships (/)
├── license.html               # Print & Profit Commercial Use License (/license/)
├── 404.html                   # Custom 404 page
├── robots.txt                 # Search engine rules pointing to sitemap.xml
└── Gemfile                    # github-pages & webrick dependencies
```

---

## Content Editing

- **Update 4-step guide, perks, authorized sellers, or membership platforms:** Edit `_data/sell.yml`.
- **Update commercial license terms:** Edit `license.html`.
- **Update social, community, or 3D platform links:** Edit `_data/site_links.yml`.

---

## Local Preview

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://127.0.0.1:4000`.

---

## GitHub Pages & Custom Domain Cutover (`sell.karenchaudesigns.com`)

`url` and `baseurl` are intentionally omitted from `_config.yml` so GitHub Pages (`jekyll-github-metadata`) automatically:

- Uses `preview_links` (pointing to `karenchaudesigns.github.io/website*`) while previewing at `https://karenchaudesigns.github.io/website-sell/`
- Switches to production `links` (`https://www|learn|shop.karenchaudesigns.com`) once a custom domain is attached

When ready to switch to `sell.karenchaudesigns.com`:

1. In your DNS provider, add a `CNAME` record for `sell` pointing to `karenchaudesigns.github.io`.
2. In GitHub repo **Settings → Pages**, enter `sell.karenchaudesigns.com` under **Custom domain** and click **Save** (GitHub creates the `CNAME` file automatically on `main`).
3. Wait for DNS/certificate verification, then enable **Enforce HTTPS**.
