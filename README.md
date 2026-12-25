# Robo Skyline

Jekyll builds the [Robo Skyline homepage](https://roboskyline.ca/) and
[privacy policy](https://roboskyline.ca/privacy-policy/) as static HTML.
GitHub Actions publishes the site to Cloudflare Workers Static Assets.

## Architecture

```mermaid
flowchart TD
    subgraph Publish["Publishing a change"]
        Push["Push to main"] --> Build["GitHub Actions runs Jekyll"]
        Build --> Check["Verify files in _site/"]
    end
    subgraph Visit["Visiting the site"]
        Browser["Browser"] -.->|"Name lookup"| DNS["Cloudflare DNS with DNSSEC"]
        Browser -->|"HTTP or www"| Redirect["Cloudflare 301 redirect"]
        Redirect --> Canonical["https://roboskyline.ca"]
        Browser -->|"Direct HTTPS"| Canonical
    end
    Check -->|"Wrangler deploys _site/"| Worker["robo-skyline Worker · static files"]
    Canonical -->|"Custom domain"| Worker
```

The Worker serves the generated files directly. There is no application server,
database or client-side JavaScript. GitHub Pages is disabled. Publishing uses
GitHub Actions and does not require Cloudflare Builds or its GitHub app.

| Where to make a change | What it controls |
| --- | --- |
| [Jekyll configuration](_config.yml) | Site metadata, pretty URLs and build exclusions. The canonical origin is `https://roboskyline.ca` with an empty `baseurl`. |
| [GitHub Actions](.github/workflows/cloudflare.yml) | Production build, file checks and deployment on pushes to `main`. |
| [Wrangler configuration](wrangler.jsonc) | Worker name, compatibility date, `workers.dev` access and the `_site/` assets directory. |
| Cloudflare dashboard | Domain registration and renewal, transfer lock, WHOIS privacy, DNSSEC, DNS records, Worker custom domain, TLS certificates and redirects. |

Cloudflare manages registration and authoritative DNS for `roboskyline.ca`.
Auto-renewal, the transfer lock, WHOIS redaction and DNSSEC are enabled.
The root domain is attached to the Worker as a **custom domain**. A proxied
`www` CNAME points to the root. Cloudflare's **Always Use HTTPS** setting
upgrades HTTP requests. A **301 redirect** sends `www` to the HTTPS root
domain and preserves the path and query string. For example,
`https://www.roboskyline.ca/privacy-policy/?ref=site` redirects to
`https://roboskyline.ca/privacy-policy/?ref=site`.

## Pages and visual design

| Source | Purpose |
| --- | --- |
| [index.html](index.html) | Homepage with the logo, service cards and contact link. |
| [privacy-policy.md](privacy-policy.md) | Markdown content for `/privacy-policy/`, rendered with Kramdown. |
| [Default layout](_layouts/default.html) | Shared HTML, SEO tags from `jekyll-seo-tag`, font links, favicon and page content. |
| [Header](_includes/header.html) and [footer](_includes/footer.html) | Sticky navigation, mobile menu, contact address and privacy link. |
| [Stylesheet](assets/css/style.css) and [logo](assets/images/logo.png) | CSS custom properties, responsive layouts and the image used in the hero and favicon. |

The layout uses a 960px maximum content width, a dark header and footer, light
blue and cream backgrounds, and red accents. The service cards use CSS Grid.
At 640px and below, a checkbox and CSS selectors toggle the navigation menu.
Browsers fetch Rajdhani for headings and Inter for body text from Google Fonts.

The `mailto:` links open the visitor's email client with the site's Gmail
address as the recipient. They work independently of the legacy WHC mail
forwarding records retained in DNS. The site has no contact form or analytics
integration. Review the privacy policy before adding data collection or
changing providers.

## Local development

Use Ruby 3.4 to match CI. Bundler installs Jekyll and the SEO plugin from
[Gemfile](Gemfile) using the versions in [Gemfile.lock](Gemfile.lock).

```bash
bundle install
bundle exec jekyll serve
```

Open [the local site](http://127.0.0.1:4000/). Edit the source files directly.
Jekyll regenerates `_site/`, which Git ignores.

## Build and deploy

Run the production build and a deployment dry run from the repository root.
Node.js 24 runs the same Wrangler version as CI.

```bash
JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter
find _site -type f | sort
npx wrangler@4.176.2 deploy --dry-run
```

The current build produces two HTML files, one stylesheet and the logo.
CI checks that all four files are nonempty and that `wrangler.jsonc` is absent
from the output. If you add a public page or asset, update the checks as needed.

GitHub Actions uses the repository variable `CLOUDFLARE_ACCOUNT_ID` and the
encrypted repository secret `CLOUDFLARE_API_TOKEN`. Only the deployment step
receives the token. Its **Individual Workers Editor** permission is scoped to
`robo-skyline`. It cannot change DNS or registration settings.

## Verify or roll back a release

Check the [deployment run](https://github.com/ArthurFaisman/Robo-Skyline/actions/workflows/cloudflare.yml)
and the responses below. Expect two `200` responses and a `301` with the
original path and query string in the `Location` header.

```bash
curl -I https://roboskyline.ca/
curl -I https://roboskyline.ca/privacy-policy/
curl -I 'https://www.roboskyline.ca/privacy-policy/?ref=site'
```

To undo a site release, roll back to the last working Worker version in
Cloudflare and revert the faulty commit on `main` so the next deployment
keeps the fix. Restore any DNS or redirect changes separately in Cloudflare.

