# Notepad

### Built with
* Typescript
* SASS
* Parcel

### GitHub Pages

In the repository's **Settings > Pages**, set **Source** to **GitHub Actions**.
The deployment workflow builds and publishes the site on pushes to `main`, or
when run manually from the **Actions** tab.

The workflow uses Node.js 24 LTS (from `.nvmrc`), installs dependencies with
`npm ci`, and publishes Parcel's `dist` output using the repository's Pages base
path.

Parcel's JSON sourcemap dependency pins `@lezer/lr` to 1.4.8 to avoid an
incompatible parser update that fails builds with `Undefined dialect json specified`.
