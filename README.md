# FITIN3D

FITIN3D is an interactive 3D sizing and fit website featuring Room Fit, Box Packer, Cake Sizer, and Tank & Pot. This repository contains the latest user-supplied website version, prepared for **GitHub-connected Netlify deployments**.

## Repository structure

```text
FITIN3D-GitHub-Repository/
├── index.html        # Complete website, including CSS, JavaScript and embedded logo
├── netlify.toml      # Static-site publish configuration
├── .gitignore        # Keeps local/system files out of Git
└── README.md         # Setup and future update instructions
```

## 1. Put this code in GitHub

**New repository:** Sign in to https://github.com, create a repository (for example `fitin3d`), then upload the **contents** of this folder (`index.html`, `netlify.toml`, `.gitignore`, `README.md`) to the repository root and commit to the `main` branch. GitHub's web upload might not display dotfiles in some local file pickers; you can create `.gitignore` directly in GitHub if needed.

**Existing repository:** Open your existing FITIN3D GitHub repository, replace its root `index.html` with this one, add `netlify.toml` if missing, and commit to the same branch Netlify is already watching. **Do not create another repository or Netlify project if the existing connection works.**

Alternatively, from a terminal in the folder (for a **new** repository):

```bash
git init
git branch -M main
git add index.html netlify.toml .gitignore README.md
git commit -m "Set up FITIN3D website for Netlify"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your real GitHub values. Authentication may be needed. Do not run `git init` again in an existing cloned repository.

## 2. Connect to Netlify (one-time setup only)

1. In https://app.netlify.com choose **Add new project** → **Import an existing project**.
2. Choose **GitHub**, authorize the integration, and select the FITIN3D repository.
3. Set **production branch** to `main` (or your actual deployment branch).
4. Leave the **build command** empty. The `netlify.toml` file sets **publish directory** to `.` (repository root).
5. Deploy. Netlify builds/deploys again automatically when new commits reach the production branch.

If your Netlify site is **already linked to the repository**, skip the one-time connection step. Check the project's repository settings and deployment branch instead.

## 3. Make future changes

1. Edit `index.html` locally or on GitHub.
2. Commit and push the changes to the branch Netlify watches.
3. Open **Netlify → Deploys** to confirm the latest deploy succeeded.
4. Refresh the website to see your update. The website retains its existing Netlify URL.

For every new FITIN3D upgrade, replace only the files that changed; no manual ZIP drag-and-drop deployment is required.

## Local preview

Opening `index.html` directly may work, but a local HTTP server better reflects production behavior:

```bash
python3 -m http.server 8000
```

Visit http://localhost:8000. Internet access is required for the Google Fonts and Three.js CDN assets.

## Notes

- This is a **static site**: no Node/npm build or framework installation is required.
- The logo is embedded as a data URI inside `index.html`; no separate logo asset is needed.
- Three.js r128 is loaded from cdnjs and fonts are loaded from Google Fonts.
- A successful deploy does not replace testing. Check mobile scrolling, gestures, calculator accuracy, WebGL graphics and animations in a browser.
