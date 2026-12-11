# portfolio

Personal portfolio site for Bryan Cabrera — iOS & macOS engineer in Miami, FL.
Also hosts app legal pages (privacy, terms, support), one folder per app.

Static HTML/CSS/JS, no build step.

## Structure

```text
index.html    Single-page portfolio
styles.css    Design system + legal page styles
script.js     Nav scroll-spy (works without JS)
404.html      Not-found page
assets/       Photos and app assets
drft/         DRFT legal pages: privacy/, terms/, support/
privacy/      Redirect to /drft/privacy/ (same for terms/, support/)
CNAME         Custom domain for GitHub Pages
.nojekyll     Serve files as-is, no Jekyll build
```

## Develop

```bash
python3 -m http.server 8000
```

## Deploy

Hosted on GitHub Pages at https://bryancabrera.xyz, served from the root
of `main`. Pushing to `main` deploys.

App Store Connect links to `/drft/privacy`, `/drft/terms` and
`/drft/support`: keep those paths working.
