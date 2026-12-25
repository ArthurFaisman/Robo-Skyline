# Robo Skyline Website

A minimalist corporate website built with Jekyll and deployed via GitHub Pages.

## Project Structure

```
_config.yml              Jekyll configuration (title, URL, plugins)
Gemfile                  Ruby dependencies
.gitignore               Excludes generated files, local state and credentials
Gemfile.lock             Locked dependencies for macOS and Linux
wrangler.jsonc           Cloudflare Worker and static assets directory
_layouts/
  default.html           Base HTML5 layout (head, header, content, footer)
_includes/
  header.html            Sticky navigation bar with responsive mobile menu
  footer.html            Contact email, privacy link, copyright
assets/
  css/
    style.css            All custom styles (CSS variables, responsive breakpoints)
index.html               Homepage — hero, services, contact CTA
privacy-policy.md        Privacy policy page
.github/
  workflows/
    pages.yml            GitHub Actions workflow for building and deploying
```

## Dependencies

- **Ruby** >= 3.2 (CI uses 3.3; locally any 3.2+ works)
- **Bundler** (ships with Ruby)
- **Jekyll** ~> 4.3 (installed via Bundler)
- **jekyll-seo-tag** — generates `<meta>` and Open Graph tags automatically

No JavaScript frameworks, build tools, or external CSS libraries are used.

## Local Development

```bash
bundle install
bundle exec jekyll serve
```

The site will be available at `http://127.0.0.1:4000/`.

## Cloudflare deployment

The `robo-skyline` Worker serves the static files Jekyll generates in `_site/`.
Run these commands from the repository root to validate a release locally.

```bash
bundle install
JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter
npx wrangler deploy --dry-run
```

The output should contain only the home page, privacy policy, logo and stylesheet.
The canonical URL stays at `https://roboskyline.ca` on all builds.

## GitHub Pages during migration

The site deploys automatically via the GitHub Actions workflow at `.github/workflows/pages.yml` on every push to `main`.

**First-time setup:** In the GitHub repository, go to **Settings > Pages** and set the source to **GitHub Actions**.

Once deployed, the site is available at:

```
https://roboskyline.ca/
```

