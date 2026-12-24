# Staylora

Staylora is a responsive, installable Progressive Web App (PWA) for outfit planning and wardrobe organization. It supports Arabic and English and includes women's, men's, girls' and boys' wardrobes.

## Run locally

Open `staylora.html` in a browser to preview the site. Camera access, offline support and installation require serving the files from `localhost` or HTTPS.

## Install on mobile or desktop

Deploy the files to an HTTPS host, then open the site in a supported browser:

- Android: use the browser's **Install app** or **Add to Home screen** action.
- iPhone/iPad: use Safari's **Share → Add to Home Screen** action.
- Desktop: use the browser's **Install app** action when available.

The app shell is cached for offline use. Wardrobe photos are remotely hosted and need an internet connection.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the site on pushes to `main`. Create a GitHub repository, push these project files to its `main` branch, and allow GitHub Actions to deploy Pages.

## Data note

This static version stores preferences and sample usage numbers in the current browser only. Real cross-user visitor and benefit reports require an analytics service or backend.
