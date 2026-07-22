# Baskar P — Portfolio

A single-file, dependency-free portfolio site (HTML/CSS/JS, Space Grotesk + Inter, light/dark mode,
scroll reveals, responsive down to mobile). No build step required.

## Files
- `index.html` — the entire site
- `assets/` — project case study images (extracted from your portfolio PDF)

## Run locally
Just open `index.html` in a browser, or serve it:
```bash
python3 -m http.server 8080
# visit http://localhost:8080
```

## Deploy to GitHub Pages (free, ~2 minutes)

1. Push this folder's contents to your repo:
   ```bash
   cd portfolio
   git init
   git remote add origin https://github.com/Baskar0581/Portfolio.git
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git push -u origin main
   ```
   (If the repo already has commits, use `git pull origin main --allow-unrelated-histories` first,
   or `git push -u origin main --force` if you want this to replace what's there.)

2. On GitHub: go to your repo → **Settings → Pages** → under "Build and deployment", set
   **Source: Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.

3. GitHub will publish it at:
   ```
   https://Baskar0581.github.io/Portfolio/
   ```
   (takes 1–2 minutes after the first push)

## Alternative: Vercel / Netlify
Drag-and-drop the `portfolio` folder onto vercel.com/new or app.netlify.com/drop for an instant
live URL with a custom domain option — no GitHub required.

## Notes / next steps
- The contact form currently opens the visitor's email client via `mailto:` (no backend). Swap in
  a service like Formspree, Web3Forms, or a small serverless function if you want submissions
  captured server-side.
- Social links (LinkedIn/Behance/Dribbble) are placeholders (`href="#"`) — add your real profile
  URLs in the Contact section.
- Case study images were extracted from your existing portfolio PDF at reasonable web resolution.
  Swap in higher-res exports if you have the original design files.
