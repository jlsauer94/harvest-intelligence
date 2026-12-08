# Harvest Intelligence — institutional website

Independent static website for GitHub Pages. No application code, operational data, credentials, third-party assets, tracking or external fonts are included.

## Preview

Run `python -m http.server 8080` in this directory and open http://localhost:8080. English is the default. Use PT/EN to change language; Portuguese is carried between local HTML links using `?lang=pt`. No browser storage is used.

## Files

- `index.html`: platform overview, implemented capabilities, planned roadmap and technology.
- `privacy.html`, `terms.html`: bilingual institutional policies.
- `assets/css/style.css`, `assets/js/main.js`: responsive presentation and language/navigation behavior.
- `assets/images/landscape.svg`: original conceptual agricultural illustration, no real field data.
- `assets/images/social-card.png`: original social preview.
- `favicon.svg`: original identity.
- `robots.txt`, `sitemap.xml`, `.nojekyll`: GitHub Pages and search metadata.

## Publication — approval required

Target: https://jlsauer94.github.io/harvest-intelligence/

Before the first public push, review files and diff and obtain express approval. Verify the authenticated GitHub account is `jlsauer94`; inspect the target repository and its purpose before changing it. Do not overwrite existing work. After approval, commit and push to main, configure Pages from main/root, wait for deployment and verify HTTPS plus all published links. Do not publish the ignored review directory.

The main agricultural project is separate and must not be modified. No Phase 08 work is included. Implemented capability descriptions follow the supplied project brief and are not an independent audit of the agricultural application. The application's privacy policy requires separate review before production integration.
