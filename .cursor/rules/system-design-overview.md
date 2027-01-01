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
| `index.html` | Illustrated introduction, three services at `#studio` and an email button at `#contact`. |
| `privacy-policy.md` | Studio, support and RoboBuzzer preview privacy information, revision date and section names. |
| `_layouts/policy.html` | Renders the date, title, summary, table of contents and article. |
| `_layouts/default.html` | Shared document shell, SEO metadata, local font preload, favicon, skip link and main content. |
| `_includes/` | Shared header, footer and decorative arrow for email links. |
| `assets/css/style.css` | Typography, colours, focus and motion preferences, page layouts and responsive rules. |
| `assets/fonts/` | DM Sans and Fraunces variable WOFF2 files and SIL licenses. |
| `assets/images/` | Maple marks, browser and touch icons, lookout SVG and sharing card. The original logo.png is excluded from the build. |
| `_brand/` | Alternative Highrise and Orbit marks, excluded by Jekyll. |
| `Gemfile`, `Gemfile.lock` | Jekyll and SEO plugin dependencies. |
| `.github/workflows/cloudflare.yml`, `wrangler.jsonc` | Production build checks and deployment of static assets. |

## Rendering and maintenance

- Use `relative_url` for site links. The site lives at the domain root with an
  empty `baseurl`. Keep `url` set to `https://roboskyline.ca` for canonical links.
- Keep a title in each page's front matter. The SEO plugin emits metadata
  and JSON-LD. Increment the `?v=` value for the stylesheet in the default
  layout or the social image in the homepage when that asset changes.
- The policy layout turns `page.sections` into links with Liquid's `slugify`.
  Match these names to the level-two Markdown headings and test the generated
  Kramdown IDs, especially when changing punctuation. Keep the direct link
  `/privacy-policy/#robobuzzer-preview` stable and distinguish
  the preview from the planned service in RoboBuzzer’s separate draft.
- The shared contact address comes from `site.email`. Review the privacy text
  before adding any third-party resources, data collection or contact forms.
- Pushes to `main` build with Ruby 3.4, verify the public files and publish
  with Node.js 24 and Wrangler. See the [README](../../README.md) for domain
  settings, deployment credentials, local checks and rollback.

## Design tokens and layout

| CSS property | Value or role |
| --- | --- |
| `--maple-surface`, `--maple-surface-container-low` | Warm paper and the services section |
| `--maple-on-surface`, `--maple-on-surface-variant` | Brown headings and secondary text |
| `--maple-primary`, `--maple-on-primary` | Green links, headline accent and primary button |
| `--maple-focus` | Keyboard outline |
| `--maple-display-family`, `--maple-body-family` | Fraunces display type and DM Sans copy |
| `--maple-button`, `--maple-illustration` | Button and illustration corner radii |

- `.wrap` centres content at a maximum width of 1240px. The wordmark uses
  the full Maple head. Browser tabs use the simplified miniature.
- The hero pairs the introduction with `.lookout`, a self-contained SVG
  of Maple above the water. The sharing card is a separate PNG.
- Above 800px the hero and policy use two columns and the services use
  three. On smaller screens the illustration follows the copy, services
  stack and policy links precede the article. Both header links stay visible.
- Navigation and the email button have a minimum target size of 44px.
  Scrolling and button transitions respect reduced motion.
