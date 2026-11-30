# 26ad-site

The public website for 26AD (`26ad.in`). A static site built from content files; it is not part of the 26AD application.

The plan is `docs/build-plans/BP-58-public-website.md` in the `26ad` repository. Decisions D1 to D13 there govern this repository:
Astro, plain Markdown and JSON content, four languages as path prefixes (`/`, `/hi/`, `/mr/`, `/gu/`), booking handled by the 26AD
app (links only), the marketing module's approved changes arriving as pull requests, and `/b/*` and `/.well-known/*` never owned
by the site.

Status: empty scaffold. No page is published or indexable until the owner marks it final.
