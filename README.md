# Dakarapu Adhitya — DevOps Portfolio

A single-page portfolio site built with plain HTML and CSS (no JavaScript, no frameworks, no build step). Designed to look like a CI/CD dashboard — pipeline status bar, tagged skill inventory, project cards with status pills, and a commit-log style experience timeline.

## Files

```
portfolio/
├── index.html              ← the entire site (HTML + embedded CSS)
└── assets/
    ├── profile.jpeg                    ← your photo
    └── Dakarapu_Adhitya_Resume.pdf     ← downloadable resume
```

## How to publish this on GitHub Pages

1. Create a new GitHub repository.
   - If you want it at `https://<your-username>.github.io`, name the repo exactly `<your-username>.github.io` (e.g. `Adhityadakarapu.github.io`).
   - If you want it at a sub-path instead (e.g. `https://<your-username>.github.io/portfolio`), name the repo whatever you like (e.g. `portfolio`) — it'll just live at that path instead.

2. Upload these files to the repo, keeping the same folder structure (`index.html` at the root, `assets/` folder alongside it).

3. In the repo, go to **Settings → Pages**.

4. Under "Build and deployment," set **Source** to "Deploy from a branch," choose the `main` branch and `/ (root)` folder, then save.

5. Wait 1–2 minutes. GitHub will show you the live URL at the top of that Pages settings screen.

## How to add a new project later

Open `index.html`, find the `<div class="project-grid">` section, and copy one of the `<div class="project-card">...</div>` blocks just above the `add-more-card` div. Edit the title, description, tags, and the two `href="#"` links (swap in your live demo URL and GitHub repo URL).

## How to add a new certification later

Find `<div class="cert-list">`, copy one `<div class="cert-row">...</div>` block, and edit the name and source/date.

## How to update project links

Each project card currently has placeholder links:

```html
<a href="#" target="_blank" rel="noopener">Live Demo ↗</a>
<a href="#" target="_blank" rel="noopener">Repo ↗</a>
```

Replace the `#` with your actual demo URL and GitHub repo URL for that project.

## How to update your LinkedIn

In the Contact section, find the LinkedIn card and replace the `href="#"` with your actual LinkedIn profile URL.
