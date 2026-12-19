# First Page

Marketing site for First Page, a small business that builds simple websites for school leavers starting out (tutoring, selling things, local services).

It is one static page with no build step. GitHub Pages serves it straight from the root of the `main` branch, and changes pushed to `main` go live within a minute or two.

## Fill in the placeholders

Anything still to be decided is marked with the word `TODO` and highlighted yellow on the page. Find them all with:

```
grep -n TODO index.html
```

Fill each one in, then reload the page and check no yellow is left. The email address appears in two places (the visible link and the `TO` variable in the script at the bottom of `index.html`).

## Change the name

The working name "First Page" appears in the page title, the header, the About heading and the footer. Search for `First Page` in `index.html` and replace it. Settle the name before you choose the repository name, because the repository name becomes part of the web address.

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
