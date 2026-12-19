# Splashify — User Documentation

Merchant-facing documentation site for the Splashify Shopify app. It uses the same
setup as the Shoppable Image Product Pins docs: Jekyll + the
[Cayman](https://github.com/pages-themes/cayman) remote theme, with a custom layout.

This README is excluded from the published site (see `exclude` in `_config.yml`).

## Structure

| Path | Purpose |
|---|---|
| `_config.yml` | Site title, theme, URL settings |
| `_layouts/default.html` | Cayman layout with Splashify logo and footer |
| `_includes/head-custom.html` | Support chat / analytics snippets (commented out until IDs are set) |
| `assets/css/style.scss` | Theme overrides (shared with the Shoppable Image docs, plus a few additions) |
| `assets/images/logo.svg` | Header logo and favicon (placeholder: replace with the real app icon) |
| `images/` | Diagrams and screenshots used in pages |
| `*.md` | One page per topic, linked from `index.md` |

Pages: `index`, `getting-started`, `billing`, `onboarding`, `campaigns`,
`campaign-editor`, `design-settings`, `display-rules`, `analytics`, `faq`, `privacy-policy`.

## Conventions

- Each page starts with front matter (`layout: default`, `title`, `description`),
  a `[← Back to Home](index)` link, an `# H1`, and `* TOC` / `{:toc}`.
- Link between pages **without** `.md` or `.html`: `[Analytics](analytics)`,
  `[Priority](display-rules#priority)`. Anchors are kramdown auto IDs.
- Images use relative paths: `![Alt](./images/file.png)`.

## Preview locally

```bash
cd _resources/document
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
# open http://127.0.0.1:4000
```

## Deploy to GitHub Pages

1. Copy the contents of this folder to the root of the docs repository (or a `/docs` folder).
2. In the repository's **Settings → Pages**, set the source to that branch and folder.
3. Custom domain: add a `CNAME` file containing the domain, and set `url` in `_config.yml`
   (e.g. `url: "https://splashify.example.com"`).
4. Project page without a custom domain (`https://<user>.github.io/<repo>/`):
   set `baseurl: "/<repo>"` in `_config.yml`.

## Before publishing

- [ ] Replace `assets/images/logo.svg` with the real Splashify app icon.
- [ ] Confirm the App Store URL in `_layouts/default.html` and `getting-started.md`
      (currently `https://apps.shopify.com/splashify`).
- [ ] Confirm the support email in `privacy-policy.md`.
- [ ] Add Crisp / Google Analytics IDs in `_includes/head-custom.html` (or leave disabled).
- [ ] Add a `CNAME` and set `url` once the domain is decided.
- [ ] Add real screenshots (see list below).

## Screenshots to capture

The diagrams in `images/` are SVG wireframes. Real screenshots can be added next to them
(PNG, ~1600 px wide). Suggested captures:

| File | Page | What to capture |
|---|---|---|
| `images/plan-billing.png` | billing | Plan & billing page with both plan cards |
| `images/setup-guide.png` | onboarding | Dashboard setup guide (4 steps) |
| `images/dashboard.png` | onboarding | Dashboard stats + chart |
| `images/theme-app-embed.png` | getting-started | Theme Editor → App embeds → Splashify on |
| `images/campaign-list.png` | campaigns | Campaigns table |
| `images/templates.png` | campaigns | Create campaign → template grid |
| `images/campaign-editor.png` | campaign-editor | Full editor with a slide selected |
| `images/design-tab.png` | design-settings | Design tab |
| `images/display-rules-tab.png` | display-rules | Display rules tab with page rules |
| `images/countdown-notice.png` | display-rules | Countdown notification on a storefront |
| `images/analytics.png` | analytics | Analytics page with chart and table |
