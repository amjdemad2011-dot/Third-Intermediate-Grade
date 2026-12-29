# Third Intermediate — Landing Page

A one-page animated landing page for GitHub Pages.

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `third-intermediate`).
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Your site will appear at `https://YOUR-USERNAME.github.io/third-intermediate/`.

## Customize the class button
Open `index.html`, find:
`<a class="enter" href="#" id="enterLink">`
Replace `#` with your WhatsApp or Telegram invitation URL. You can then remove the small click-handler alert at the bottom of the file if you want.

## Notes
- GSAP and Google Fonts are loaded from CDNs, so internet access is needed for those enhancements.
- The page still displays if GSAP fails to load.
