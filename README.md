# vipin-resume

Personal resume site for **Vipin Kamalasanan**, deployed via GitHub Pages.

**Live site →** `https://vipinoceans.github.io/vipin-resume`

---

## Stack

- Pure HTML + CSS — zero dependencies, zero build step
- Hosted on GitHub Pages (free)
- Print-ready via `@media print`

---

## Deploy in 3 steps

```bash
# 1. Fork or clone this repo
git clone https://github.com/vipinoceans/vipin-resume.git
cd vipin-resume

# 2. Push to GitHub
git remote set-url origin https://github.com/YOUR_USERNAME/vipin-resume.git
git push -u origin main

# 3. Enable GitHub Pages
# Go to: Settings → Pages → Source → Deploy from branch → main / root
# Your site will be live at: https://YOUR_USERNAME.github.io/vipin-resume
```

---

## Customise

All content lives in `index.html`. Edit directly — no framework, no config files.

To update the resume, edit `index.html` and push:

```bash
git add index.html
git commit -m "update: add new role"
git push
```

GitHub Pages auto-deploys on every push to `main`.

---

## Print / PDF

Open the live URL in Chrome → File → Print → Save as PDF.  
The layout is optimised for print via `@media print` styles.
