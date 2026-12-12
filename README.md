# Louisville Recovery Sangha

A lightweight Jekyll migration of https://www.louisvillerecoverysangha.com/ for GitHub Pages. No Node, JavaScript framework, external fonts, analytics, or backend required.

## Local development

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000/sangha/. To serve at the root locally use `bundle exec jekyll serve --baseurl ""`.

## Editing

- Weekly schedule: `_data/meetings.yml`
- Navigation: `_data/navigation.yml`
- Email: `_config.yml`
- PayPal and mailing list URLs: `_data/services.yml`
- Content: root HTML and Markdown pages
- Design: `assets/site.css` and `_layouts/default.html`

## Deploy

In GitHub Settings → Pages select Deploy from a branch → main → / (root). Free GitHub Pages requires a public repository; private source requires an eligible paid GitHub plan. Preview at https://hayshopkins.github.io/sangha/.

Before going live, verify the current schedule and venue names, enter the verified PayPal donation link and mailing list signup URL, export existing subscribers from Wix securely (never commit subscriber data), and review the copy with the group. The email links are intentional fallbacks, not automated donation or subscription processing. Historical retreat details are marked closed. The original lotus illustration is a new local SVG, not a copied Wix asset.

For custom domain deployment, set `url: "https://www.louisvillerecoverysangha.com"` and `baseurl: ""` in _config.yml, configure the custom domain in Pages settings, verify domain ownership, and follow GitHub's DNS instructions. Enable HTTPS. Preserve the existing email MX/TXT records and keep Wix running until the new site is tested. Existing page paths are preserved; confirm generated extensionless URLs and redirects on the deployed site.

Source content reviewed from the existing site's home, about-us, meetings, contact, donate and retreats pages. No DNS changes or Wix cancellation are included.
