# johnazz.dev

Personal site for [johnazz.dev](https://johnazz.dev): selected work, a short
introduction, and marketing pages for Nitrate and Canonic.

Static HTML and one stylesheet. No build step, no framework, no third-party
scripts or fonts. Editing a file in `public/` is the whole build.

## Layout

```
public/                 ← the only directory that is deployed
  index.html            home — Fieldnotes layout
  nitrate/index.html    Nitrate page      → /nitrate
  canonic/index.html    Canonic page      → /canonic
  404.html              served for unmatched paths
  _headers              response headers
  assets/site.css       the whole stylesheet
  assets/*.png|jpg      product imagery
  assets/*.svg          pixel glyphs + favicon
design/study.html       the three-direction design study this was built from
docs/BRIEF.md           brief, project set, asset and route notes
wrangler.jsonc          inert — see Deploy
```

Everything outside `public/` — this README, the design record, the brief — is
deliberately not published. Verified: those paths 404 in the deployed output.

## Deploy

**Cloudflare Pages**, project `johnazz-dev`, built from Git.

- **Production branch: `main`.** A push to `main` builds and deploys to
  `https://johnazz.dev` in roughly 20–40 seconds.
- **Every other branch gets a preview URL.** Pushing `dev` serves
  `https://dev.johnazz-dev.pages.dev`.
- **Build output directory: `public`.** Build command is empty — there is
  nothing to compile. Nothing outside `public/` is published.
- The custom domain `johnazz.dev` is attached to the project, proxied through
  Cloudflare, which issues the certificate. `http://` 301s to `https://`.
- `johnazz-dev.pages.dev` always exists and cannot be deleted, so each page
  carries a `<link rel="canonical">` pointing at `johnazz.dev`.

Cost: **$0**. Static asset requests are free and unlimited on Pages, and the
static site has no build step to consume build minutes.

`wrangler.jsonc` is a leftover from the Workers static-assets path that was
tried before Pages. Pages does not read it, so it is inert and slightly
misleading; it is kept only until we decide whether to move to a Worker later.

## Workflow

`main` is protected. Changes land through a pull request from `dev`:

1. Commit to `dev`, push. Cloudflare builds a preview at
   `https://dev.johnazz-dev.pages.dev` — check the change there.
2. Open a PR `dev` → `main`.
3. **The owner merges.** Agents must never merge, approve, or push to `main`
   directly.
4. The merge triggers the production build.

No approving review is required, deliberately. The repo is a solo project and
GitHub forbids approving your own PR, so a required review blocks the branch
forever — it made PRs unmergeable by the only person who can merge them. And
because the agent pushes with the owner's own token, GitHub cannot tell the two
apart: "the agent does not merge" is a rule the agent follows, not something
branch protection can enforce. For a hard technical gate, give the agent its own
GitHub identity and require a review from the owner.

Enforced on `main` (GitHub branch protection, verified):

| rule | value |
|---|---|
| changes must come through a PR | yes |
| approving reviews required | none — see above |
| applies to admins too | **yes** — no direct pushes, by anyone |
| force pushes | blocked |
| branch deletion | blocked |

Because admins are included, a direct push to `main` is rejected outright
(`protected branch hook declined`). To land an urgent change anyway, temporarily
disable protection, push, and re-enable it — do not leave it off.

## Design

The home page is the **Fieldnotes** direction chosen from the study in
`design/study.html`: a sticky intro column, an asymmetric image spread, and a
dated index of earlier work. Editorial serif headings with Helvetica Neue body,
one hairline rule weight, no cards, no gradients.

Project marks are 16×16 pixel art authored as SVG (`assets/lincoln-8bit.svg`,
`assets/openvelo-16bit.svg`, `assets/versai-bubble.svg`). They are ink
silhouettes with the interior knocked out to the page paper colour, drawn flush
at a multiple of 16px with `image-rendering: pixelated`.

`design/study.html` also contains the two rejected directions (Index, Studio)
and is kept only as a record — it is not linked from the site.

## Contact

`hello@johnazz.dev`, routed through Cloudflare Email Routing to Gmail. Verified
deliverable: the address accepts at the Cloudflare MX while an unconfigured
address is rejected, so it is a specific rule and **not** a catch-all.

The site's `mailto:` never appears literally in the served HTML — Cloudflare's
Email Address Obfuscation rewrites it to `/cdn-cgi/l/email-protection#<hex>`.
To check what address a deployed page is publishing, decode the hash (first byte
is the XOR key, the rest is the address).

## Status

Published. Outstanding content work:

- Personal photographs for the About spread.
- A clean Canonic capture — the current screenshot shows a local working file path.
- Owner confirmation of the abbreviated résumé dates and product copy.
- The Nitrate support/privacy/terms pages stay at `johnjazzi.github.io/Nitrate/`
  by choice, so `/nitrate` here is a marketing page only and the App Store
  listing URLs are unchanged.
