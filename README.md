# SEO Free Inspector website

Static site for the SEO Free Inspector Chrome extension, ready for GitHub Pages. No build step.

## Pages
| File | Purpose |
|---|---|
| index.html | Landing page |
| privacy.html | Privacy Policy (paste this URL into the Chrome Web Store) |
| terms.html | Terms & Conditions |
| support.html | Support, FAQ, bug reporting |
| changelog.html | Release notes |
| 404.html | Not-found page |

## Publish on GitHub Pages
1. Create a new **public** repository named `seo-free-inspector`.
2. Upload all files in this folder to the root of the repository (keep the `assets` folder and `.nojekyll`).
3. Go to **Settings > Pages**, set **Source: Deploy from a branch**, **Branch: main / (root)**, and save.
4. After a minute the site is live at `https://abdulseo143.github.io/seo-free-inspector/`.

## Before you submit to the Chrome Web Store
- The **Add to Chrome** buttons point to the Chrome Web Store listing.
- The store submission sheet (kept outside this repository) has ready-to-paste answers for the Privacy practices tab.
- Update `changelog.html` and the version in the pages when you ship a new version, and update the privacy policy if the extension starts handling new data.
