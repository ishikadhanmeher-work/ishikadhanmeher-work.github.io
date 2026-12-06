# Ishika Dhanmeher — Portfolio

A static website: `index.html`, plus an `assets` folder with images and downloadable PDFs. There's no build step and nothing to install.

**Important:** unzip it first (right-click → Extract All), then open `index.html` from the extracted folder. If you open it from inside the zip, the images won't load, because they're in `assets/img`.

## Put it online for free with GitHub Pages (about 5 minutes)

1. Make a free account at github.com.
2. Click **New repository** and name it `yourusername.github.io` (your real GitHub username). Set it to **Public** and create it.
3. Click **Add file → Upload files**. Drag in **everything inside this folder**: `index.html`, `README.md`, `.nojekyll` and the whole `assets` folder. Then click **Commit changes**.
4. Go to **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
5. After 1–2 minutes your site is at `https://yourusername.github.io`.

## Folder layout

```
index.html                 the website
assets/img/                every picture on the site
assets/downloads/          PDFs people can download: résumé, decks, scripts, case studies
```

## Adding things yourself

- **A new downloadable PDF:** put it in `assets/downloads/`. Every gallery in `index.html` (the `G` list near the bottom) has a `d:'File-Name.pdf'` entry, which adds the Download button inside that gallery.
- **A new picture:** put it in `assets/img/` and reference it as `assets/img/your-file.jpg`.
- **Videos:** upload them to YouTube or Instagram and link to them, or keep MP4s under about 20 MB and put them in `assets/video/`. GitHub's web upload accepts files up to 25 MB.
- **LinkedIn:** search `index.html` for `const LINKEDIN=''` and paste your profile URL between the quotes.
- **Résumé:** replace `assets/downloads/Ishika-Dhanmeher-Resume.pdf` with a new file that has the same name.

Keep this zip somewhere personal, like your own Google Drive or your laptop. It's the whole site and doesn't depend on your company accounts.
