# Notepad

### Built with

- Typescript
- CSS
- Vite

### GitHub Pages

In the repository's **Settings > Pages**, set **Source** to **GitHub Actions**.
The deployment workflow builds and publishes the site on pushes to `main`, or
when run manually from the **Actions** tab.

The workflow uses Node.js 24 LTS (from `.nvmrc`), installs dependencies with
`npm ci`, and publishes Vite's `dist` output using the repository's Pages base
path.
