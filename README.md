# GitHub Pages Site

Simple static site with:
- Navbar: name/logo on left, three links to Section One, Middle Section, and Footer.
- Section 1: image with overlay words.
- Section 2: image block.
- Section 3: footer.

## Customize
- Edit the brand text in `index.html` (search for `Your Name`).
- Replace Unsplash image URLs in `index.html` with your own images if you prefer.

## Run Locally
Just open `index.html` in your browser.

## Deploy to GitHub Pages
### 1) Create a GitHub repository
Create a new repo (e.g., `github_pages`) in your GitHub account.

### 2) Initialize git and push
```zsh
cd /Users/apple/Documents/github_pages
git init
git add .
git commit -m "Initial site"
git branch -M main
# If you use SSH remotes
# git remote add origin git@github.com:<YOUR_USERNAME>/github_pages.git
# If you use HTTPS remotes
# git remote add origin https://github.com/<YOUR_USERNAME>/github_pages.git
# Push
# git push -u origin main
```

Or with GitHub CLI (if installed):
```zsh
cd /Users/apple/Documents/github_pages
git init && git add . && git commit -m "Initial site" && git branch -M main
# Replace with your username and desired repo name
gh repo create <YOUR_USERNAME>/github_pages --public --source=. --remote=origin --push
```

### 3) Enable GitHub Pages
- On GitHub: go to "Settings" → "Pages".
- Under "Source", choose "Deploy from a branch".
- Select branch `main` and folder `/ (root)`.
- Save. Wait 1–2 minutes for deployment.

### 4) Visit your site
- Project site URL: `https://<YOUR_USERNAME>.github.io/github_pages/`
- User/Org site (if you name repo `<YOUR_USERNAME>.github.io`): `https://<YOUR_USERNAME>.github.io/`
