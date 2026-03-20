# ToMenu — Website

Static website for [**tomenu.sk**](https://tomenu.sk), hosted on Cloudflare Pages.

ToMenu is a food menu discovery app for the Slovak Republic — aggregating daily lunch menus from restaurants, presented as a list view and a Tinder-style swipe feed.

---

## Structure

```
ToMenu-website/
├── index.html              # Main landing page
├── style.css               # Shared brand styles (import in all pages)
├── 404.html                # 404 error page
├── manifest.json
├── robots.txt
├── sitemap.xml
├── favicon.svg             # Logo mark (icon in circle, dark bg)
├── fork.svg                # Dark variant (icon only, light bg)
├── green_primary.svg       # Primary logo (icon + wordmark, dark bg)
│
├── api/
│   ├── index.html          # API documentation for developers
│   └── style.css           # API-specific styles (imports /style.css)
│
├── privacy/
│   └── index.html          # Privacy policy (SK)
│
├── tos/
│   └── index.html          # Terms of service (SK)
│
└── deletion/
    └── index.html          # Data deletion instructions (SK)
```

## Pages

| Route | Description |
|---|---|
| `/` | Landing page — hero, swipe demo, features, FAQ, newsletter |
| `/api` | Developer docs — endpoint reference, authentication, API key request |
| `/privacy` | Privacy policy (GDPR compliant) |
| `/tos` | Terms of service |
| `/deletion` | Data deletion instructions |

## Brand

- **Primary color:** Forest Mint `#34C471`
- **Dark background:** Midnight Navy `#1A1A2E`
- **Light background:** Warm Sand `#F9F6F0`
- **Heading font:** Patrick Hand (Google Fonts)
- **Body font:** Poppins (Google Fonts)

All brand rules are enforced via CSS variables in `style.css`. Never hardcode colors or fonts — always use the variables.

## Logos

Three approved variants — use the right one for context:

| File | Variant | Use when |
|---|---|---|
| `green_primary.svg` | Primary logo | Icon + wordmark. Dark backgrounds, headers. |
| `favicon.svg` | Logo mark | Icon only in circle. App icon, favicon, small placements. |
| `fork.svg` | Dark variant | Icon only. Light/white backgrounds. |

## Languages

The site supports **Slovak (sk)**, **English (en)**, and **Czech (cs)**. Language is auto-detected from the browser and saved to `localStorage`. Users can cycle through languages via the toggle button.

Translations are baked into each page's inline script — no separate locale files needed for the main pages.

## APK Download

The download button links directly to the latest GitHub Release:

```
https://github.com/toomcis/tomenu-app/releases/latest/download/tomenu.apk
```

To publish a new version: create a GitHub Release on the `tomenu-app` repo, attach the `.apk` named `tomenu.apk`. The download button updates automatically.

## Deployment

Hosted on **Cloudflare Pages**. Push to `main` to deploy.

```bash
# New feature branch
git checkout -b feature/your-change

# When ready
git checkout main
git merge feature/your-change
git push origin main
```

## Contact

[contact@tomenu.sk](mailto:contact@tomenu.sk) · [tomenu.sk](https://tomenu.sk) · made in Levice 🇸🇰