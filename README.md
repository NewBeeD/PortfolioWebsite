# Portfolio Website

Single-file static portfolio site.

## Local Preview

Open `index.html` directly in a browser, or serve the folder with any static file server.

## Deploy To Render Without Blueprint

This project does not need a `render.yaml` file or any build tooling.

Use these settings in the Render dashboard:

- Service type: `Static Site`
- Repository: this repo
- Branch: `main`
- Root directory: leave blank
- Build command: leave blank
- Publish directory: `.`

### Included Fallback Page

This repo includes a root-level `404.html` page so Render can show a branded not-found page instead of a generic fallback when a route does not exist.

### Steps

1. Push this repo to GitHub.
2. In Render, select `New` -> `Static Site`.
3. Connect the GitHub repository.
4. Set the branch to `main`.
5. Leave `Root Directory` empty.
6. Leave `Build Command` empty.
7. Set `Publish Directory` to `.`
8. Click `Create Static Site`.

After the first deploy, Render will serve `index.html` from the repo root and redeploy automatically on each push to `main`.

## Optional Next Step

If you want a custom domain, add it from the Render service settings after the first successful deploy.
