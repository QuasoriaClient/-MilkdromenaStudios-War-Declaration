# Quasoria Client — War Declaration

A responsive, single-file static page for Quasoria Client's playful 2026 call-out: no actual beef, but a real complaint about the fake client in the matchup. It includes the unfinished-client admission, source links, and a copy-to-clipboard action. No build step or third-party assets are required.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 4173 --bind 0.0.0.0
```

Then open `http://localhost:4173`.

## Deployment

Merging to `main` runs `.github/workflows/deploy-pages.yml` and publishes `index.html` to GitHub Pages.

## Source context

The evidence panel references the public [MilkdromedaStudios/all-of-eaglercraft](https://github.com/MilkdromedaStudios/all-of-eaglercraft) repository. It points directly to the launcher source and describes the claim as an interpretation of the route and labels shown there.
