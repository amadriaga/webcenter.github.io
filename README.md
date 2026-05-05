# Webcenter Website

Source for [webcenter.info](https://webcenter.info) — hosted on GitHub Pages.

## Project Structure

```
webcenter-website/
├── index.html          # Homepage
├── about.html          # About page
├── contact.html        # Contact page with form
├── 404.html            # Custom 404 page
├── styles.css          # Styles
├── script.js           # JavaScript
├── CNAME               # GitHub Pages custom domain (webcenter.info)
├── _headers            # Security headers (for Cloudflare Pages if migrated)
└── email-setup/        # Email setup reference docs
```

## Deployment — GitHub Pages

Repo: `https://github.com/amadriaga/webcenter.github.io`

1. Push to `main` branch — GitHub Pages auto-deploys
2. Custom domain is set via `CNAME` file (`webcenter.info`)
3. In repo Settings → Pages → Custom domain → `webcenter.info`, enable HTTPS

## Cloudflare DNS (required for custom domain)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | `@` | `185.199.108.153` | DNS only |
| A | `@` | `185.199.109.153` | DNS only |
| A | `@` | `185.199.110.153` | DNS only |
| A | `@` | `185.199.111.153` | DNS only |
| CNAME | `www` | `amadriaga.github.io` | DNS only |

> Keep Cloudflare proxy **off (grey cloud)** for GitHub Pages — HTTPS is handled by GitHub.

## Contact Form

Uses Formspree. Update the action URL in `contact.html` with the Webcenter form endpoint.

## Local Development

```bash
python -m http.server 8000
# visit http://localhost:8000
```
