# Launchpad Designs

Marketing site for Launchpad Designs, a small business that builds hand-coded one-page sites and WordPress sites for school leavers starting out (tutoring, online shops, local services).

It is one static page with no build step. GitHub Pages serves it straight from the root of the `main` branch, and changes pushed to `main` go live within a minute or two.

## Fill in the placeholders

Anything still to be decided is marked with the word `TODO` and highlighted yellow on the page. Find them all with:

```
grep -n TODO index.html
```

Fill each one in, then reload the page and check no yellow is left. The email address appears in two places in the "Tell us about your idea" section: the "Prefer email?" link and the "Email us" button.

## Connect the contact form

The "Contact us" pop-up sends enquiries through [Web3Forms](https://web3forms.com), the same setup as Sandcastle Tutoring. The access key is already in the `access_key` field near the bottom of `index.html`. Enquiries go to the email address that key was registered with. To send them somewhere else, make a new key at web3forms.com and swap it in.

## Add or change drawings

All the drawings are in `images/`:

- "Meet the team": `team-illustration.png`
- "Who it's for" icons: `doodle-tutoring.png`, `doodle-shop.png`, `doodle-services.png`
- "Hand-drawn illustrations" examples: `doodle-camera.png`, `logo.png`, `doodle-portrait.png`, `doodle-map.png`, `doodle-dividers.png`

To add another example, save a square PNG (about 400 x 400, transparent or white background) in `images/`, then add this inside `<div class="doodles">` in `index.html`:

```
<figure class="drawing">
  <img src="images/your-drawing.png" width="400" height="400" alt="Short description of the drawing" loading="lazy">
  <figcaption>your label</figcaption>
</figure>
```

## Logo and favicon

The header logo is `images/logo.png` (also shown in the "your logo" tile). The browser tab icon is `images/favicon.png`, and `images/apple-touch-icon.png` is used when someone saves the site to a phone home screen. To change the logo, replace all three.

## Change the name

The name "Launchpad Designs" appears in the page title, the header, the About heading, the footer, and the subject line of contact form emails. To change it, search for `Launchpad Designs` in `index.html` and replace every match. Settle the name before you choose the repository name, because the repository name becomes part of the web address.

## Files

- `index.html` holds all the content, styles and a little JavaScript.
- `assets/fonts/` holds Fraunces, Inter and Caveat (all SIL Open Font License), so the site loads nothing from other websites.
- `images/` is where photos and project screenshots go. Keep each image under about 300 KB.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish on GitHub Pages

1. Create a new public repository on GitHub.
2. Push this folder to it (commands are in the chat or below).
3. In the repository, open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. The site appears at `https://YOUR-USERNAME.github.io/REPO-NAME/` after a minute or two.

```
git init -b main
git add .
git commit -m "First version of the site"
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

## Custom domain later

Buy the domain, add it under Settings, Pages, Custom domain, and follow GitHub's DNS steps. This adds a `CNAME` file to the repository. Do this before printing any QR codes or business cards that point at the site.
