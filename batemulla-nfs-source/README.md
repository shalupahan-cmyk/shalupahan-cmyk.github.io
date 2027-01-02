# Batemulla NFS — Online Web Game

A browser-based 3D racing game for phones, tablets, laptops and desktop PCs.

## Publish on GitHub Pages

1. Create a new **Public** GitHub repository, for example `batemulla-nfs`.
2. Upload the contents of this folder to the repository root. `package.json`, `index.html`, `src/`, `public/` and `.github/` must be at the root level. Do not put the project inside another nested `Batemulla-NFS/` folder.
3. Commit to the `main` branch (or `master`).
4. In the repository, open **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
5. Open the **Actions** tab. The `Deploy Batemulla NFS` workflow installs dependencies, builds the game and publishes it.
6. When deployment is complete, open the URL shown in **Settings → Pages**. Share that HTTPS URL. Players do not need Node.js, npm or the ZIP file.

See [ONLINE-SETUP-SI.md](ONLINE-SETUP-SI.md) for the Sinhala instructions.

## Play

Use a modern browser with WebGL 2 and graphics acceleration. On phones, use the on-screen driving controls. Gyroscope steering requires a supported device/browser and motion permission on the HTTPS website.

## Hosting note

Solo driving works on GitHub Pages. The invitation-based private two-player feature needs the Worker/API and database configuration described in the full source README; GitHub Pages by itself is static hosting and does not provide that server API.
