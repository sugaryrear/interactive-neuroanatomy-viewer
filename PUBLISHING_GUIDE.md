# Beginner guide: publish this project on GitHub Pages

This guide assumes you have downloaded and unzipped `interactive-neuroanatomy-viewer.zip` on Windows.

## 1. Test it on your computer first

1. Open the unzipped folder.
2. Double-click `index.html`.
3. The portfolio page should open in your browser.
4. Click **Open full 3D viewer** or scroll to the embedded viewer.
5. Drag the mouse over the brain to rotate it; use the wheel to zoom.

If the browser shows a blank model or blocks modules, run a small local web server:

1. Open the project folder in File Explorer.
2. Click the address bar, type `cmd`, and press Enter.
3. In the black Command Prompt window, run `py -m http.server 8000`.
4. Open `http://localhost:8000` in Chrome or Edge.
5. Keep that Command Prompt window open while testing. Press `Ctrl+C` to stop the local server.

## 2. Create the GitHub repository

1. Sign in at <https://github.com/>.
2. Click the **+** in the top-right corner, then **New repository**.
3. Repository name: `interactive-neuroanatomy-viewer`
4. Description: `Browser-based 3D neuroanatomy demo built with Three.js, featuring mouse-controlled orbit, zoom, labels, and an illustrative right frontal parasagittal lesion.`
5. Choose **Public** if you want employers and the public to see it.
6. Check **Add a README file** only if you are creating the repository empty and plan to replace that README with the supplied one. It is also fine to leave it unchecked and upload the supplied README.
7. Click **Create repository**.

## 3. Upload the project files

1. On the new empty repository page, choose **Add file → Upload files**.
2. Open the unzipped project folder in File Explorer.
3. Select the contents of the folder (not just the outer folder): `index.html`, `viewer.html`, `README.md`, `PUBLISHING_GUIDE.md`, `LICENSE`, and `.nojekyll`.
4. Drag them into GitHub's upload area.
5. Scroll down and click **Commit changes**.

The important part: `index.html` and `viewer.html` must be in the repository's top level. Do not put them inside an extra nested folder.

## 4. Turn on the live public website

1. In the repository, click **Settings**.
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set the branch to **main** and the folder to **/(root)**.
5. Click **Save**.
6. Return to **Settings → Pages** after the deployment finishes and click **Visit site**.

Your address will look like:

`https://YOUR-GITHUB-USERNAME.github.io/interactive-neuroanatomy-viewer/`

Copy the real address into the Live demo section of `README.md` and commit that small update. Also open `index.html`, find `YOUR-GITHUB-USERNAME` in the GitHub repository link near the top, replace it with your actual GitHub username, and commit that update.

## 5. Update the project later

When you improve the viewer, upload the changed files to the same repository and commit them. GitHub Pages automatically republishes the site from the configured branch.

## What about Vercel?

Vercel can also import a GitHub repository and automatically deploy on each push. For this simple static site, GitHub Pages is the easiest first deployment and avoids an extra account/dashboard. Vercel is a good alternative when you later build a more complex app. Check current plan terms before using Vercel for a commercial or client-facing business project; its Hobby plan is intended for personal, non-commercial use.

## What about the existing XAMPP website?

XAMPP can serve static HTML files, so you could put a copy of this project under your Apache `htdocs` folder and link to it from your existing site. However, that only stays online while the computer, Apache, router, and internet connection are working. Exposing a home XAMPP server to the public internet also requires careful firewall, router, HTTPS, and server-security configuration. For an employer-facing demo, use GitHub Pages first and simply link to it from your existing website.

The `genesonafork.sytes.net` hostname appears to use a No-IP-branded dynamic-DNS domain. Do not change its DNS settings just to publish this project. If you later want a custom hostname for the portfolio, check what DNS record types your No-IP account supports; No-IP says its free branded domains do not support creating CNAME subdomains. A separate normal domain or the default GitHub Pages URL is simpler.
