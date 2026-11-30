# CLAUDE.md — 26ad-site

Static website for `26ad.in`. Governed by `docs/build-plans/BP-58-public-website.md` in the `26ad` repository (decisions D1 to D13).

* No server code, no database, no secrets in this repository.
* Pages in `content/<lang>/`, data in `data/`, nothing indexable until marked final; fixture copy is `DRAFT` and `noindex`.
* The site never owns `/b/*` or `/.well-known/*` (Caddy serves them).
* Every change is a pull request; the marketing module's approved cards arrive the same way and are revertible.
* Do not hardcode addresses or secrets. Do not use paid GitHub features.
