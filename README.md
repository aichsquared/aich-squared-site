# AICH Squared — Website

A static, single-page site for AICH Squared, an AI consulting studio that builds custom AI workflows and solutions.

## Structure

```
index.html      Page content
css/style.css   All styling
js/script.js    Mobile nav + footer year
```

No build step, no dependencies — just static files.

## Before you publish

1. **Update the contact email.** Search for `hello@aichsquared.com` in `index.html` (it appears twice) and replace it with your real address.
2. **Swap in a real "Book a call" link** if you use Calendly/Cal.com — currently the CTA points to the contact form.
3. Optional: replace the favicon (`<link rel="icon">` in `index.html`) with a proper logo file.

## Hosting on GitHub Pages

1. Create a new GitHub repository (e.g. `aich-squared-site`) and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
5. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

### Using a custom domain (e.g. aichsquared.com)

1. In **Settings → Pages**, add your domain under **Custom domain**.
2. At your domain registrar, add a `CNAME` record pointing to `<your-username>.github.io`.
3. GitHub will add a `CNAME` file to the repo automatically and provision HTTPS shortly after.

## Local preview

Open `index.html` directly in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
