# Portfolio (static site)

Single-file portfolio: open `index.html` in a browser, or deploy the **whole `portfolio` folder** to the web.

## Folder contents

| File | Purpose |
|------|--------|
| `index.html` | Site (HTML + CSS + JS) |
| `favicon.svg` | Tab icon (**NB**) |
| `README.md` | This file |

## Step 1 — Optional: canonical URL for social previews

After you know your live URL, add these lines inside `<head>` in `index.html` (next to the other `og:*` tags):

```html
<meta property="og:url" content="https://YOUR_USERNAME.github.io/YOUR_REPO/" />
<link rel="canonical" href="https://YOUR_USERNAME.github.io/YOUR_REPO/" />
```

Also add a **1200×630** image (e.g. `og-image.png`) in this folder for rich previews on LinkedIn/WhatsApp:

```html
<meta property="og:image" content="https://YOUR_USERNAME.github.io/YOUR_REPO/og-image.png" />
```

## Step 2 — Deploy (pick one)

### A) GitHub Pages

1. Create a new repository on [GitHub](https://github.com/new) (e.g. `portfolio`).
2. Upload this folder’s files to the repo root **or** push with Git.
3. Repo **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, branch **main** (or `master`), folder **`/ (root)`**.
4. Wait ~1 minute; your site will be at `https://<username>.github.io/<repo>/`.

If the site shows **404**, check that `index.html` is at the repository root (not inside another folder).

### B) Netlify (drag and drop)

1. Go to [Netlify Drop](https://app.netlify.com/drop) (or Netlify dashboard → Add site → Deploy manually).
2. Drag the **`portfolio`** folder (the one containing `index.html`).
3. Netlify gives you a random URL; you can rename the site under **Site settings → Domain management**.

### C) Cloudflare Pages, Vercel, etc.

Same idea: connect the repo or upload the folder; set **publish directory** to the folder that contains `index.html`.

## Step 3 — Custom domain (optional)

Buy a domain (or use a student bundle), then follow your host’s docs to point DNS to GitHub Pages / Netlify. Update `YOUR_PUBLIC_URL` and any `og:image` URLs to use `https://yourdomain.com`.

## Local preview

Double-click `index.html` or from this folder run:

```bash
npx --yes serve .
```

Then open the URL shown (often `http://localhost:3000`).

---

Questions: keep iterating on content (projects, resume PDF, LinkedIn) in `index.html` and redeploy.
