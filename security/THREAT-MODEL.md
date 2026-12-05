# Threat model (rule 1.6) — keep it to one page; review when the hosting options change

Reviewed: 2026-12-05

A public template: a static bookmark start page (HTML, JS, YAML), no server code, no login, no database.
Hosted by whoever uses it (Docker/nginx, Firebase, Cloudflare, Netlify, any static host); the Docker image is
published from release tags.

## What we protect
- Users' trust in the code: the page runs in their browser and links to their tools
- The published Docker image and release zip

## Entry points
- Browser → static host or nginx; `config/*.yaml` edited by the site owner
- Pull requests and releases (`.github/workflows/release.yml`, `release-zip.yml`)

## Trust boundaries
- Site owner's config → page (treated as data, rendered under CSP) → links leave only when clicked

## Top threats and what stops them
| Threat | Mitigation | Rule |
|---|---|---|
| Script injection through config | CSP meta tag (`default-src 'self'`, `script-src 'self'`, `form-action 'none'`, `base-uri 'none'`) | 14.2 |
| Clickjacking | `frame-ancestors 'none'` in nginx, `_headers`, `firebase.json` | 14.2 |
| Dotfiles served | nginx 404 for `/.`; Firebase ignores `**/.*` | 2.7 |
| Tracking of visitors | no third-party loads, `Referrer-Policy: no-referrer` | 4.2 |
| Malicious change in a release | changes through reviewed pull requests | 16.x |

## Open risks
Tracked privately in the company risk register while unfixed; security acknowledged them on 2026-12-05: R-HBT-01, R-HBT-02, R-HBT-03.
Details are not published until fixed (then they move to the changelog).
