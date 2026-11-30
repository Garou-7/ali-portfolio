# Ali Saliev — Resume Portfolio

A responsive, frontend-only personal portfolio built with HTML, CSS and vanilla JavaScript.

## Run locally

Open `index.html` in a browser. For local development, VS Code Live Server is recommended.

## Add your profile photo

1. Put your image inside the `assets/` folder.
2. Open `index.html`.
3. Find the image element near the top of the page:

   ```html
   <img class="hero-photo" src="assets/your-photo.jpg" alt="Portrait of Ali Saliev">
   ```

4. Replace `assets/your-photo.jpg` with your actual image path and filename. For example:

   ```html
   <img class="hero-photo" src="assets/ali-photo.png" alt="Portrait of Ali Saliev">
   ```

The initials placeholder will remain visible until the image path points to a valid image.

## Deploy

Upload the project directory to GitHub Pages, Netlify, Cloudflare Pages or another static host. No backend is required.

## Customise

- Content, navigation and photo path: `index.html`
- Layout, responsive breakpoints and visual effects: `style.css`
- Mobile menu, reveal animations and desktop pointer effects: `script.js`
- CV file: `assets/Ali_Saliev_CV.docx`

## Notes

- Desktop cards include hover lift, pointer-following light and a very subtle tilt effect.
- Touchscreens do not receive hover-only interactions.
- Reduced-motion preferences are respected.
- The website uses no framework or build step. Google Fonts are loaded externally; system fallbacks are configured.
