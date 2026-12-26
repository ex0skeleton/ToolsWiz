# ToolsWiz
A responsive web tool directory, ready for GitHub Pages. No install, npm command, build step, or backend required.

## Files
- `index.html` — page content, fourteen web tool links, five Android app links, SEO and sharing metadata.
- `css/styles.css` — AetherGlass 3-level frosted slate and warm orange UI, responsive centered flexbox grid, and WebP background styling (`blur(7px) brightness(50%)`).
- `js/sounds.js` — local synthesized sounds, enabled by default.
- `js/app.js` — card interactions.
- `assets/logo.svg` and `assets/favicon.svg` — transparent-background monogram SVGs.
- `assets/favicon.png` — transparent PNG favicon.
- `assets/apple-touch-icon.png` — black-background PNG icon for iOS.
- `assets/og-image.png` — 1200 × 630 social sharing image using the black-background logo badge.
- `assets/bg.webp` — WebP background artwork.

## Update your existing repository in VS Code
1. Extract or copy the contents of the `ToolsWiz` folder into your existing ToolsWiz repository folder. Replace the matching files. Keep your repository's `.git` folder.
2. Open your repository folder in VS Code. Confirm `index.html` is directly at its root, with `css/`, `js/`, and `assets/` beside it.
3. Preview by opening `index.html`, or using Live Server.
4. In the VS Code terminal, run:

```sh
git status
git add .
git commit -m "Update ToolsWiz UI, tools, background, and transparent logo"
git push origin main
```

If Git says the remote has newer commits, run `git pull --rebase origin main` and resolve any reported conflicts before pushing again. Never force push just to bypass that error.

## GitHub Pages
If already enabled, pushing to the published branch triggers an update automatically. Otherwise, in GitHub go to Settings → Pages → Deploy from a branch → main → / (root) → Save.

Metadata assumes this exact public URL:
https://ex0skeleton.github.io/ToolsWiz/

If your repository has a different name or capitalization, update the absolute URLs in `index.html` (`canonical`, `og:url`, `og:image`, `og:image:secure_url`, `twitter:image`). Keep local CSS, JS and asset paths relative.
