# Robo Skyline Website

A static Jekyll website served by Cloudflare Workers Static Assets.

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
    cloudflare.yml       GitHub Actions workflow for building and deploying
```

## Dependencies

- **Ruby** 3.4 in CI
- **Bundler** as specified in `Gemfile.lock`
- **Jekyll** ~> 4.3 (installed via Bundler)
- **jekyll-seo-tag** — generates `<meta>` and Open Graph tags automatically

Node.js 24 runs Wrangler during deployment. The site has no client-side JavaScript.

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
npx wrangler@4.176.2 deploy --dry-run
```

The output should contain only the home page, privacy policy, logo and stylesheet.
The canonical URL stays at `https://roboskyline.ca` on all builds.

Each push to `main` triggers [the deployment workflow](.github/workflows/cloudflare.yml).
Set the GitHub Actions variable `CLOUDFLARE_ACCOUNT_ID` and repository secret
`CLOUDFLARE_API_TOKEN`. Use an Individual Workers Editor token for
`robo-skyline` only. Only the deploy step receives this secret.

Manage the custom domain, HTTPS and the `www` redirect in Cloudflare. The
deployment workflow has no DNS or registrar permissions. Verify both
[the homepage](https://roboskyline.ca/) and [the policy](https://roboskyline.ca/privacy-policy/)
after changes. To undo a site release, roll back the Worker in Cloudflare and
revert the corresponding change on `main` before the next deployment.

