# 🏍️ Honda CG 125 & CD 70 Bike Lights Store

Static e-commerce storefront for Honda CG 125 and CD 70 bike lights.

## Deploy to Netlify

This project is plain HTML, CSS, and browser JavaScript. It does not need a build command.

1. Push the repository to GitHub.
2. In Netlify, choose **Add new site → Import an existing project** and select this repository.
3. Set **Base directory** to the repository root, **Build command** to blank, and **Publish directory** to `.`.
4. Deploy. The same settings are recorded in `netlify.toml`.

The site expects `index.html` at the repository root, with `app.js`, `style.css`, `favicon.svg`, and the product images under `assets/`.

## Local preview

Use `npm start` or `npm run dev` to serve the root directory locally.

## Important repository status

At the time this Netlify configuration was added, `index.html`, `app.js`, and `style.css` in the repository contained placeholder text rather than the website source. Replace those placeholders with the actual storefront files and add the referenced product images to `assets/` before deploying, or Netlify will publish a blank/nonfunctional site.
