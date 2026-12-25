# Robo Skyline system design

Robo Skyline is a two-page Jekyll 4.x site for a small software studio. All
templates and CSS are local. The public pages have no client-side JavaScript,
form backend, analytics integration, theme gem, Sass, collections or blog.

## Architecture

```mermaid
flowchart TD
    Homepage["index.html"] --> Layout["Default layout"]
    Policy["privacy-policy.md"] --> Kramdown --> Article["Policy layout"]
    Article --> Layout
    Includes["Header, footer and arrow"] --> Layout
    Config["_config.yml and jekyll-seo-tag"] --> Layout
    Layout --> Site["_site/"]
    Assets["CSS, images, fonts and licenses"] --> Site
    Site --> Check["GitHub Actions verifies output"]
    Check --> Worker["Wrangler deploys to robo-skyline"]
    Worker --> Domain["https://roboskyline.ca"]
    WWW["www.roboskyline.ca"] -->|301| Domain
```

## File map

| Path | Responsibility |
| --- | --- |
| `_config.yml` | Title, description, canonical URL, contact address, plugins, build exclusions and pretty URLs. |
| `index.html` | Introductory copy, art, email link and studio section. |
| `privacy-policy.md` | Policy summary, update date, section names and Markdown body. |
| `_layouts/policy.html` | Renders the date, title, summary, table of contents and article. |
| `_layouts/default.html` | Shared document shell, SEO metadata, local font preload, favicon, skip link and main content. |
| `_includes/` | Shared header, footer and decorative arrow for email links. |
| `assets/css/style.css` | Typography, colours, focus and motion preferences, page layouts and responsive rules. |
| `assets/fonts/` | DM Sans and Space Grotesk variable WOFF2 files and SIL licenses. |
| `assets/images/` | Beacon SVG and skyline WebP. The original logo.png is excluded from the build. |
| `_brand/` | Alternative Highrise and Orbit marks, excluded by Jekyll. |
| `Gemfile`, `Gemfile.lock` | Jekyll and SEO plugin dependencies. |
| `.github/workflows/cloudflare.yml`, `wrangler.jsonc` | Production build checks and deployment of static assets. |

## Rendering and maintenance

- Use `relative_url` for site links. The site lives at the domain root with an
  empty `baseurl`. Keep `url` set to `https://roboskyline.ca` for canonical links.
- Keep a title in each page's front matter. The SEO plugin emits metadata
  and JSON-LD. The homepage also sets its social image.
- The policy layout turns `page.sections` into links with Liquid's `slugify`.
  Match these names to the level-two Markdown headings and test the generated
  Kramdown IDs, especially when changing punctuation.
- The shared contact address comes from `site.email`. Review the privacy text
  before adding any third-party resources, data collection or contact forms.
- Pushes to `main` build with Ruby 3.4, verify the public files and publish
  with Node.js 24 and Wrangler. See the [README](../../README.md) for domain
  settings, deployment credentials, local checks and rollback.

## Design tokens and layout

| CSS property | Value or role |
| --- | --- |
| `--ink`, `--text` | Navy headings and secondary copy, #112639 and #364959 |
| `--paper`, `--sky` | Warm paper and sky, #faf8f1 and #bbdbeb |
| `--signal`, `--rule` | Red accents and translucent navy dividers |
| `--display` | Space Grotesk for the wordmark and labels. DM Sans is the body and headline face. |
| `--header`, `--gutter` | Header height and responsive horizontal margins |

- `.wrap` centres content. On the homepage, `.site-header` overlays the sky.
  The two links beside `.wordmark` stay visible across breakpoints.
- `.hero` positions `.skyline` behind the copy. At 850px and below the
  illustration moves under the copy and the top edge fades into the sky.
- `.studio` and `.policy-grid` use two columns above 850px. The policy's
  `.contents` navigation is sticky on wide screens and inline on phones.
- At 540px and below, the footer and contents list stack vertically. Smooth
  scrolling and button motion respect the visitor's reduced-motion setting.
