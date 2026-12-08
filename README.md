# Arun KP – Personal Homepage

Static academic homepage (single `index.html`, no build step, no dependencies).

## Deploy with GitHub Pages
1. Create a new **public** repository named `<your-github-username>.github.io`
   (this gives you the address `https://<your-github-username>.github.io`).
2. Upload everything in this folder to the repository root (keep `index.html` at the top level).
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. Wait 1–2 minutes, then open the address above.

## Editing
- All content is in `index.html`; edit it directly on GitHub (pencil icon) or locally and commit.
- Email is assembled by a small script near the bottom of the file so it does not appear in the page source. To change it, edit the `u` and `d` arrays in that script.

## Custom domain (optional)
Add a file named `CNAME` containing your domain, and set the DNS records as described in the GitHub Pages docs.
