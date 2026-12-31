[![github-pages](https://github.com/munierujp/imgcalc/actions/workflows/github-pages.yml/badge.svg)](https://github.com/munierujp/imgcalc/actions/workflows/github-pages.yml)
[![lint](https://github.com/munierujp/imgcalc/actions/workflows/lint.yml/badge.svg)](https://github.com/munierujp/imgcalc/actions/workflows/lint.yml)

# imgcalc

Web app for calculating image size from aspect ratio

<div align="center">
  <img
    src="./meta/iphone.png"
    width="300"
  >
</div>

## Deployment

The [GitHub Pages workflow](.github/workflows/github-pages.yml) publishes
`.output/public/` on pushes to `master` or manual runs from that branch.
Set the Pages source to GitHub Actions and the custom domain to
`imgcalc.munieru.app`. The app and its service worker use the domain root (`/`).

To preview the production build locally, use the Node.js version in `.nvmrc`
and the npm version in `package.json`, then run `npm ci`, `npm run generate`
and `npm run preview`.
