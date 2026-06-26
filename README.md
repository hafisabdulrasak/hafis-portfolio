# Hafis Abdul Rasak — Portfolio

A single-page personal portfolio. Static HTML/CSS/JS — no build step, no dependencies.

## Structure

```
index.html             # the whole site (HTML + inline CSS + vanilla JS)
assets/                # portrait, CV, favicons, OG image
manifest.webmanifest
robots.txt
sitemap.xml
vercel.json            # long-cache headers for /assets
```

## Local preview

Any static server works, e.g.:

```bash
python -m http.server 8099
# open http://localhost:8099
```

## Deploy on Vercel

This is a static site — Vercel needs no build configuration.

1. Push this repo to GitHub/GitLab/Bitbucket.
2. In Vercel: **Add New → Project → Import** this repo.
3. Framework Preset: **Other** · Build Command: *(none)* · Output Directory: *(leave as root)*.
4. Deploy.

To wire up the custom domain (`hafisabdulrasak.com`), add it under **Project → Settings → Domains**. The canonical URL, sitemap, and Open Graph image references all assume the site is served at the domain root.
