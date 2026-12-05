# Data classification and flow (rules 4.1–4.7)

Reviewed: 2026-12-05

| Data | Class | Comes from | Stored in | Who can access (15.3) | Retention (21.4) |
|---|---|---|---|---|---|
| Example bookmarks and settings | public | maintainers | git (`config/`) | everyone | git history |
| Default icons and backgrounds | public | maintainers | git (`lib/`) | everyone | git history |
| Visitor data | none collected | — | — | — | — |

## Encryption per data store (rules 14.1–14.12)
| Store | At rest | In transit | In backup | Keys held by |
|---|---|---|---|---|
| GitHub repo, container registry | GitHub-managed | TLS | GitHub | GitHub |
| A user's deployment | the user's host | TLS on Firebase / Cloudflare / Netlify; plain HTTP in the Docker example unless proxied | the user's | the user's |

## Third-party services that receive data (rules 20.2, 20.3)
| Service | Data it receives | Agreement (SOC 2 report / BAA / DPA) |
|---|---|---|
| GitHub (repo, Actions, container registry) | public code and image | GitHub terms |

Classes: public · internal · confidential · PHI/PII.

## Rules for this project
- `config/` holds example data only; never passwords, tokens or keys (README).
- The page loads nothing from other sites.
