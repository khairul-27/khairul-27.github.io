# Md. Khairul Islam — Personal Portfolio

A static, dependency-free personal portfolio website built for GitHub Pages.

**Live site (once deployed):** https://khairul-27.github.io

---

## Contents

```
.
├── index.html          # The entire site — all sections live here
├── style.css           # All styling, including light/dark themes
├── script.js           # Theme toggle, mobile menu, scroll reveal, scroll spy
├── CV.pdf              # ⚠️ PLACEHOLDER — replace with your real CV
├── README.md
└── assets/
    ├── profile.svg     # ⚠️ PLACEHOLDER portrait (monogram) — replace with profile.jpg
    ├── favicon.svg     # Browser tab icon
    ├── og-image.png    # Social sharing preview card (1200×630)
    └── og-image.svg    # Editable source for the card above
```

No build step. No npm. No framework. Open `index.html` in a browser and it works.

The only external request is to Google Fonts (Newsreader + Inter). If you prefer zero external
requests, delete the two `<link rel="preconnect">` lines and the `fonts.googleapis.com` link in
`index.html`; the site falls back to Georgia and your system sans-serif and still looks clean.

---

## Part 1 — Put the site on GitHub

You only do this once.

### Step 1. Create the repository

1. Sign in at [github.com](https://github.com) as **khairul-27**.
2. Click **+** (top right) → **New repository**.
3. Repository name — type exactly:

   ```
   khairul-27.github.io
   ```

   The name must match your username exactly. This is what gives you the clean URL
   `https://khairul-27.github.io` with no `/portfolio` on the end.
4. Set it to **Public**. (GitHub Pages will not serve a private repo on a free account.)
5. Do **not** tick "Add a README file" — you already have one.
6. Click **Create repository**.

### Step 2. Upload the files

**Option A — through the browser (easiest, no tools to install)**

1. On the empty repository page, click **uploading an existing file**.
2. Drag in `index.html`, `style.css`, `script.js`, `CV.pdf`, and `README.md`.
3. Drag the **`assets` folder** in as well — the browser uploader keeps the folder structure.
4. At the bottom, write a commit message like `Initial site` and click **Commit changes**.

**Option B — with Git on your computer**

```bash
cd path/to/this/folder
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/khairul-27/khairul-27.github.io.git
git push -u origin main
```

### Step 3. Turn on GitHub Pages

1. In the repository, go to **Settings** (top bar) → **Pages** (left sidebar).
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose **main** and folder **/ (root)**. Click **Save**.
4. Wait 1–3 minutes. Refresh the page — a banner appears reading
   *"Your site is live at https://khairul-27.github.io/"*.

If you see a 404 at first, give it another two minutes and hard-refresh (`Ctrl+Shift+R`, or
`Cmd+Shift+R` on a Mac). First deployments are sometimes slow.

### Step 4. Check the deployment

Open the live URL and confirm:

- [ ] Every navigation link scrolls to the right section
- [ ] **Download CV** downloads a PDF
- [ ] **View in browser** opens the PDF in a new tab
- [ ] LinkedIn, GitHub and email links open correctly
- [ ] The dark/light toggle works and your choice survives a page refresh
- [ ] It reads well on your phone

---

## Part 2 — Replace the two placeholders

The site deploys and works immediately, but two files are placeholders. Replace both.

### Replace the CV

1. Export your CV as a PDF.
2. Rename it to exactly `CV.pdf` — capital C, capital V, lowercase `.pdf`.
   **GitHub Pages is case-sensitive.** `cv.pdf` or `CV.PDF` will give a 404.
3. In the repository, click the existing `CV.pdf` → the **pencil/edit** menu → **Upload new file**,
   or simply drag your file into the repository root and confirm the overwrite.
4. Commit. The button now serves your real CV.

The filename a visitor downloads is set separately, in `index.html`:

```html
<a class="btn btn--primary" href="CV.pdf" download="Md-Khairul-Islam-CV.pdf">
```

Change the `download="..."` value if you want a different saved filename.

### Replace the portrait

1. Crop a professional headshot to a **portrait ratio of roughly 21:25** (for example
   840 × 1000 px). Keep it under about 300 KB so the page stays fast.
2. Save it as `assets/profile.jpg`.
3. In `index.html`, find this block (search for `portrait`):

   ```html
   <div class="portrait" id="portrait">
     <img src="assets/profile.svg" alt="Portrait placeholder for Md. Khairul Islam" width="420" height="500">
   </div>
   ```

   and change it to:

   ```html
   <div class="portrait" id="portrait">
     <img src="assets/profile.jpg" alt="Md. Khairul Islam" width="840" height="1000">
   </div>
   ```

If you would rather keep the monogram, leave it as it is — it is a deliberate design, not a
broken image, and plenty of academic sites run without a headshot.

---

## Part 3 — Updating the site later

Everything is plain HTML. Edit `index.html` directly on GitHub (click the file → pencil icon →
edit → **Commit changes**) and the live site updates within a minute or two.

### Add a job

Find `<!-- ============ EXPERIENCE ============ -->` and copy an existing `<li class="timeline__item">`
block to the **top** of the `<ol class="timeline">` (newest first):

```html
<li class="timeline__item reveal">
  <div class="timeline__meta">
    <span class="timeline__date">Month Year — Present</span>
    <span class="timeline__place">City, Country</span>
  </div>
  <div class="timeline__body">
    <h3>Job title</h3>
    <p class="timeline__org">Organisation &nbsp;·&nbsp; Programme or team</p>
    <ul>
      <li>What you did, stated concretely.</li>
      <li>A second responsibility or contribution.</li>
    </ul>
  </div>
</li>
```

Keep the `reveal` class — that is what gives the block its fade-in.

### Add a project

Find `<!-- ============ PROJECTS ============ -->` and copy a `<article class="card card--project reveal">`
block. The status label at the top is just text — use *Working paper · in preparation*,
*Under review*, *Published*, *Professional work*, or whatever is accurate.

To add a link to a project (repository, DOI, preprint), add a line before `</article>`:

```html
<p><a href="https://github.com/khairul-27/your-repo" target="_blank" rel="noopener">View code on GitHub →</a></p>
```

### Add a publication

Find `<!-- ============ PUBLICATIONS ============ -->` and copy an `<li>` block. When the DOI or
journal page exists, uncomment the `pub__links` line already sitting in that block and drop the
real URL in.

### Add a certification

Find `<ul class="certs">` and add:

```html
<li class="reveal"><span>Name of the certification</span></li>
```

### Add or remove a skill

Each skill is one `<li>` inside a `<ul class="pills pills--sm">`. Add, remove, or reorder freely.
To add a whole new category, copy an entire `<article class="skillset reveal">` block.

### Change the colours

All colour is defined once at the top of `style.css` in the `:root` block (light theme) and the
`[data-theme="dark"]` block. Change `--accent` to shift the teal highlight everywhere; change
`--navy-900` to shift the dark sections. Nothing else needs touching.

### Change the metadata

The `<title>`, `<meta name="description">`, and the Open Graph tags sit in the `<head>` of
`index.html`. If you ever change the site URL, update the `og:url`, `og:image` and
`<link rel="canonical">` values to match.

---

## Optional — use a custom domain

If you later buy a domain (e.g. `khairulislam.com`):

1. Create a file named `CNAME` in the repository root containing only your domain, no `https://`:
   ```
   khairulislam.com
   ```
2. At your domain registrar, add four `A` records for the apex domain pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a `CNAME` record for `www` pointing to `khairul-27.github.io`.
3. In **Settings → Pages**, enter the domain under *Custom domain* and tick **Enforce HTTPS**
   once the certificate has been issued (this can take up to an hour).
4. Update `og:url`, `og:image` and the canonical link in `index.html` to the new domain.

---

## Accessibility and performance notes

- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`) and a skip link
- All interactive elements are keyboard reachable with a visible focus ring
- `prefers-reduced-motion` is respected — animations are switched off, not just shortened
- `prefers-color-scheme` sets the initial theme before the user touches the toggle
- Colour contrast meets WCAG AA in both themes
- `JSON-LD` Person schema for search engines
- A print stylesheet is included, so the page prints cleanly to PDF
- Total page weight, excluding the CV and fonts, is well under 100 KB

---

© Md. Khairul Islam
