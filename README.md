# tesseractlabstech.github.io

Static site for **Tesseract Labs** (Data | Web3 | Security), served by GitHub Pages at <https://tesseractlabs.tech>.

This repository holds **build output only**. It contains no application source, package manifest, tests or build scripts.

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | Single-page app shell that mounts the React bundle into `#root` |
| `assets/index.<hash>.js` | Compiled React application (Vite build) |
| `assets/index.<hash>.css` | Compiled stylesheet, including AOS scroll animations |
| `assets/*.jpg`, `assets/*.png`, `assets/*.ico` | Hero, about, feature and team images, logos and favicon |
| `privacy.html` | Privacy statement, exported from Microsoft Word as standalone HTML |
| `CNAME` | Custom domain for GitHub Pages (`tesseractlabs.tech`) |
| `_redirects` | SPA fallback rule (`/* /index.html 200`) for hosts that support it, e.g. Netlify |

## Updating the site

1. Change the application source (kept outside this repository) and run its production build.
2. Replace `index.html` and the hashed files in `assets/` with the new build output. Remove the old hashed files that are no longer referenced.
3. To change the privacy statement, edit the Word document, re-export it as HTML and overwrite `privacy.html`.
4. Commit and push to the default branch. GitHub Pages publishes the change.

Don't edit the files in `assets/` by hand. They are minified and get overwritten on every build.

## Local preview

Serve the repository root with any static file server, for example:

```bash
npx serve .
```

Then open the URL it prints.
