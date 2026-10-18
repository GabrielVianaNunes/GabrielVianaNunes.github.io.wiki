[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Deploy and publishing

## How the site goes live

The site is served by **GitHub Pages** from the `main` branch, root folder (`/`), with no build step.
The final address is **https://gabrielviananunes.github.io/** (the repository is named `GabrielVianaNunes.github.io`).

Publishing means merging into `main`: follow the cycle in [[EN-Workflow]] (release `develop` to `main`).

## After the merge

- Pages takes from a few seconds to a few minutes to update.
- Browsers and CDNs tend to serve old CSS and HTML; reload without cache before assuming something failed.
- The canonical URL and `og:url` point to `https://gabrielviananunes.github.io/`.

## Social media preview

The image `assets/img/og-image.png` (1200×630) feeds the preview on LinkedIn, WhatsApp and the like. These
platforms keep the old preview for a while; tools such as the Facebook Sharing Debugger force a recache.

## Release checklist

- [ ] Both themes, 4 languages, phone and console checked.
- [ ] `PROJECT_STATUS.md` and `README.md` updated.
- [ ] Graph updated (`graphify . --update`) when there are relevant changes.
- [ ] Release PR created and merged, and `main` to `develop` sync PR done.
