# Disha Darpan project website

Plain HTML, no build step, no external resources.

## Put your links in `config.js`
1. Build the Windows app (`scripts/build_exe.bat`), zip or keep the installer.
2. On GitHub: your app repo, **Releases**, **Draft a new release**, tag `v0.1.0`, attach the `.exe` (and later the `.apk`). Copy each file's link into `config.js`.
   (Do not put the exe in the website repo: big files belong in Releases.)
3. Optional: paste the file SHA-256 (PowerShell: `Get-FileHash .\DishaDarpan-Setup.exe`).

## Publish (free, no Netlify)
GitHub Pages: new public repo `disha-darpan-website`, upload these files (index.html at top level), Settings, Pages, deploy from branch `main` / root.
Or Cloudflare Pages: Upload assets.
