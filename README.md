# DDX Process Workflow public website

This repository contains the **public marketing website** for DDX Process Workflow. It is a Jekyll site intended for GitHub Pages at <https://ddxworkflow.com>.

> **Important:** Never add proprietary DDX application source code, its Git history, internal architecture documents, databases, logs, customer data, credentials, API keys, connection strings, or other confidential material to this repository. Only approved public website code, product descriptions, branding, and screenshots belong here.

## Local development

Requirements: Ruby 3.3.x and Bundler. Use a Ruby version compatible with the GitHub Pages Jekyll dependency set; the Jekyll 3/Liquid 4 versions used by GitHub Pages do not run on Ruby 4, where Ruby's legacy taint methods have been removed.

```sh
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000>. To build without starting the development server:

```sh
bundle exec jekyll build
```

The generated site is written to `_site/`. If Jekyll does not start, confirm Ruby and Bundler are installed, run `bundle install` again, and check the first reported dependency or configuration error. On systems with multiple Ruby versions, ensure `ruby`, `gem`, and `bundle` use the same installation. Ruby 4 is not compatible with this GitHub Pages Jekyll dependency set; use Ruby 3.3.x for local builds. Do not commit `_site/` or local bundle files.

## Site structure

- `_config.yml` — site metadata, canonical domain, and contact configuration.
- `_data/navigation.yml` — navigation labels and section links.
- `_data/features.yml` — capability-card copy.
- `_data/screenshots.yml` — expected production screenshot paths and metadata used by the gallery.
- `_includes/` — reusable header, footer, hero, workflow, feature, screenshot, and CTA components.
- `_layouts/` — custom product and default layouts, built on the GitHub Pages-supported Minima theme.
- `_sass/` and `assets/css/style.scss` — site styles and design tokens.
- `assets/js/main.js` — progressive-enhancement mobile navigation.
- `assets/images/` — public branding and reviewed product screenshots.
- `index.md`, `privacy.md`, and `404.html` — public pages.
- `.github/workflows/pages.yml` — GitHub Actions Pages build and deployment.

This is not a blog. Product copy is in `index.md`; reusable capability and navigation content is in `_data/`.

## Screenshots

Put product screenshots at the paths already listed in `_data/screenshots.yml`. The current expected assets are:

- `assets/images/ddx-dashboard.png`
- `assets/images/ddx-workflow-progress.png`
- `assets/images/ddx-state-action-diagram.png`
- `assets/images/ddx-review-threads.png`
- `assets/images/ddx-change-history.png`
- `assets/images/ddx-administration.png`

The shared screenshot include checks whether each file exists in the Jekyll site. Until it does, a neutral preview placeholder preserves the screenshot's layout and aspect ratio. When a file is added at its configured path, the real image appears automatically; no gallery markup change is needed. To add another screenshot, add its image path and metadata (`title`, `description`, `image`, `alt`, `category`, and `featured`) to `_data/screenshots.yml`. Mark at most one screenshot `featured: true` for the hero.

Before adding or updating an image, inspect the full screenshot at readable zoom. Redact or exclude personal names, email addresses, record identifiers, organization-specific or research participant information, internal URLs, IP addresses, server/database names, development banners, and confidential information. Do not fabricate replacement screenshots. If a candidate image is questionable, do not add it until it has been reviewed.

### SCREENSHOTS REQUIRING REVIEW

The six expected screenshot files listed above are not yet present in the repository. The site currently shows identifiable placeholders instead. The following supplied images require review or replacement before they can be added to this public repository:

- `ddx-administration.png` — development banner and detailed administrative, database, authentication, and system configuration areas.
- `ddx-change-history.png` — personal name, record and protocol identifiers, research and financial details, and internal field names.
- `ddx-dashboard.png` — development banners, instance details, record identifiers, and research project titles.
- `ddx-review-threads.png` — personal names, a record identifier, and research-related review discussions and financial details.
- `ddx-state-action-diagram.png` — development banner, personal names, a record identifier, research and institutional details.
- `ddx-workflow-progress.png` — personal names, a record identifier, research, institutional, and funding details.

Review candidate images outside this public repository. Add only images approved for public release, and do not deploy the site as production-ready until every image has passed the publication checks in this README.

The Pages workflow can build a preview without screenshots, but its production deploy job is gated. Only set the repository Actions variable `DDX_SCREENSHOTS_APPROVED` to `true` after all expected product screenshots have been reviewed and approved for public release. Leave it unset or set to any other value to prevent deployment.

## Updating the site

- **Navigation:** edit `_data/navigation.yml`. Section links should match IDs in `index.md`.
- **Product text:** edit `index.md` and the relevant entries in `_data/features.yml`.
- **Contact:** set `contact_email` in `_config.yml` to the approved production address. It is intentionally empty; no fake address is displayed. Until it is supplied, the contact section identifies this as a publication item.
- **Branding/favicon:** replace `assets/images/ddx-mark.svg` and update the wordmark in `_includes/header.html` if needed. Keep the favicon artwork original and approved.
- **Screenshots:** follow the process above and update `_data/screenshots.yml`.
- **Privacy:** review `privacy.md` whenever analytics, cookies, forms, or any third-party service is added. The current website has no analytics, tracking scripts, cookies, forms, or third-party widgets.

## GitHub Pages and custom domain

The `pages.yml` workflow builds the site with GitHub's Pages Jekyll action and deploys the artifact using the supported Pages deployment action. Enable GitHub Pages for the repository with **GitHub Actions** as the build and deployment source. The workflow uses GitHub-provided permissions and does not require deployment secrets.

`CNAME` contains `ddxworkflow.com`, and `_config.yml` sets `url: https://ddxworkflow.com` with an empty `baseurl`. DNS is not managed by this repository and has not been changed. In repository Pages settings, confirm the custom domain is `ddxworkflow.com` and enable HTTPS once GitHub reports it is available. Verify the production site after deployment at <https://ddxworkflow.com>.

## PUBLICATION CHECKLIST

- [ ] Add and review all expected product screenshots; replace all preview placeholders
- [ ] Confirm every screenshot has been approved for public release
- [ ] Set `DDX_SCREENSHOTS_APPROVED` to `true` only after screenshot review is complete

- [ ] Review every screenshot for sensitive information
- [ ] Confirm screenshots contain only publishable demo/test information
- [ ] Remove personal data
- [ ] Remove real research participant/subject information
- [ ] Remove confidential institutional information
- [ ] Remove development information not intended for the public
- [ ] Confirm no proprietary DDX application source code exists in this repository
- [ ] Confirm no credentials exist
- [ ] Confirm no API keys exist
- [ ] Confirm no connection strings exist
- [ ] Confirm no private repository URLs are exposed
- [ ] Verify production contact information
- [ ] Verify all navigation links
- [ ] Verify mobile layout
- [ ] Verify desktop layout
- [ ] Verify title and meta description
- [ ] Verify social preview metadata
- [ ] Verify favicon
- [ ] Verify CNAME
- [ ] Verify custom domain
- [ ] Verify HTTPS
- [ ] Verify privacy page
- [ ] Verify accessibility
- [ ] Verify no console errors
- [ ] Verify no broken images
- [ ] Verify no broken links
