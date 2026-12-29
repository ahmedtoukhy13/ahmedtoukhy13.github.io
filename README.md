# Ahmed Toukhy — portfolio page

A single static page. No build step, no JavaScript, no trackers, no external fonts.

## Files

- `index.html` — the whole page
- `styles.css` — all styling
- `assets/` — the five dashboard screenshots used on the project cards (JPEG, 1100px wide)
- `Ahmed-Toukhy-CV.pdf` — the CV the "Download CV" buttons link to

## Publish on GitHub Pages (free, ~2 minutes)

The page is designed to live at `https://ahmedtoukhy13.github.io`.

1. Sign in to github.com as **ahmedtoukhy13**.
2. Click **New repository**.
3. Repository name: **ahmedtoukhy13.github.io** (exactly this, all lowercase).
4. Set it to **Public**. Do not add a README or .gitignore.
5. Click **Create repository**.
6. On the empty repo page click **uploading an existing file**.
7. Drag in `index.html`, `styles.css`, `README.md`, `Ahmed-Toukhy-CV.pdf`, and the whole `assets` folder. Wait for all files to list, then click **Commit changes**.
8. Go to **Settings → Pages**. Under "Build and deployment" set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
9. Wait 1–2 minutes. The page is live at **https://ahmedtoukhy13.github.io**.

Every later edit: open the file on GitHub, click the pencil, change the text, commit. The page updates in about a minute.

## Notes

- The `ahmedtoukhy13.github.io` repo name is what gives the short root address. Any other repo name works too, but the page would sit at `ahmedtoukhy13.github.io/<repo-name>/`.
- To use a custom domain later, add a `CNAME` file with the domain and point the DNS at GitHub.
- The email address is in the page source as a `mailto:` link. If spam becomes a problem, the button can be swapped for a contact form.
