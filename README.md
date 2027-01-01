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
| [index.html](index.html) | Illustrated introduction, What We Do (`#studio`) and Get in Touch (`#contact`). |
| [privacy-policy.md](privacy-policy.md) | Studio, support and preview privacy disclosures. Keep the revision date current and the section list in sync with the headings. |
| [Policy layout](_layouts/policy.html) | Renders the summary, linked contents and policy inside the default layout. |
| [Default layout](_layouts/default.html) | Shared page structure, SEO tags, font preload, favicon and skip link. |
| [Header](_includes/header.html) and [footer](_includes/footer.html) | Wordmark, Home and Privacy Policy links, copyright and contact email. |
| [Stylesheet](assets/css/style.css) and [fonts](assets/fonts/) | Light Maple Grove colours and spacing, self-hosted Fraunces headings and DM Sans text with SIL licenses. |
| [Maple mark](assets/images/maple-mark.svg) and [miniature](assets/images/maple-micro.svg) | Robot head beside the studio name and simplified browser icon, with PNG fallbacks and a touch icon. |
| [Lookout](assets/images/lookout.svg) and [sharing card](assets/images/skyline-share.png) | Original lakeside scene featuring the Maple Grove waving character and its 1200 × 630 social preview. |

The homepage places the introduction beside the illustrated skyline on wide
screens. The services appear in three columns. At 800px and below, the
illustration follows the introduction, the services stack and the privacy
contents move above the article. Both navigation links stay visible
on phones. When changing the illustration or headline, update the sharing
card and its alt text in the homepage front matter as well. Increment the
`?v=` value on the stylesheet in the default layout or on the sharing card
in the homepage front matter when changing the corresponding file.

The [original artwork](assets/images/logo.png) and [alternate marks](_brand/)
stay in the repository and are excluded from the public build.

The homepage button, privacy contact and both footers use the single
`email` setting in `_config.yml`. Each link opens a draft addressed to
`support@roboskyline.ca`. The visitor sends it from their email app.
The site has no form backend or analytics integration.

The [preview notice](https://roboskyline.ca/privacy-policy/#robobuzzer-preview)
describes current RoboBuzzer data handling. The product runs separately on
Firebase. Its [privacy draft](https://robobuzzer.com/privacy) describes the
planned service. Review both notices against the deployed product whenever
sign-in, guest access, retention, providers or simulated features change.
Check the preview anchor and the [account deletion guide](https://robobuzzer.com/delete-account)
after updating the policy.

The studio reads and replies in [RoboSkyline Support](https://resend.com/inboxes/support@roboskyline.ca).
Resend receives mail for `roboskyline.ca` using the domain's MX record
in Cloudflare DNS. Cloudflare forwards RoboBuzzer support mail to the same
inbox. Changing a website link does not change mail delivery.
Test delivery and a reply before publishing a new address. Review the
privacy policy when changing providers.

The production site and its workers.dev address serve the current build.
Public version URLs are disabled so older releases cannot keep publishing
retired contact details. Check the contact links before rolling back.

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

The build produces two HTML files, one stylesheet, eight images, two fonts
and their two license files. CI checks these files and verifies that the
source-only artwork, README and Wrangler configuration stay out of the build.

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

