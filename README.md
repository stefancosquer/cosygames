# Cosy Games — website

Public multilingual website for [Cosy Games](https://cosygames.app/), an offline
Android games collection. English at `/`, French at `/fr/`, Spanish at `/es/`.
The Android app is maintained separately in a private repository. This repository
contains only the website and the public resources it needs.

## Local development

Requirements: Ruby 3.3, Bundler, Python 3.10+ for validation.

```sh
bundle install
bundle exec jekyll build
python3 check.py
bundle exec jekyll serve --host 127.0.0.1 --port 7358
```

Open http://127.0.0.1:7358/fr/. Jekyll builds to `build/site/`.

- `_data/content.json`: English, French and Spanish text.
- `_data/information.json`: translated support and legal pages.
- `_data/publisher.json`: confirmed public publisher details; omitted fields remain unpublished.
- `_config.yml`: domain, public contact, policy date and editorial review flag.
- `_layouts/` and `_includes/`: Liquid templates and original game miniatures.
  Google Play icon: Simple Icons (CC0), provenance in `assets/google-play-license.md`.
- `assets/`: styles, app icon and local Roboto fonts. Font license: `assets/LICENSE.txt`.
  `favicon.svg` reuses the app icon geometry with its own `prefers-color-scheme`
  styles: black on light browser chrome, white on dark. Keep `icon.svg` unchanged
  for the header, where the page CSS already handles the dark variant.
- Game miniatures reproduce the app home screen, including localised examples.
  Keep their composition and palette in sync when the app artwork changes.

## Deployment

Each push to `main` builds, validates and deploys the site to GitHub Pages.
Pull requests validate without deploying. A manual run from `main` can redeploy.
Only `build/site/` is uploaded, never the source tree. Enable GitHub Actions as the
Pages publishing source and set the custom domain to `cosygames.app`.

Configure the domain DNS for GitHub Pages, then enforce HTTPS when the certificate
is available. Preserve email DNS records. See the official
[custom-domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

Public Preview/Draft banners have been hidden since 2 October 2026. The publisher
confirmed the editorial review on 6 December 2026: `publication_reviewed: true` allows production indexing.
This flag records that editorial approval, not legal certification. Local builds
and the 404 page remain `noindex`; confirmed private details remain unpublished.
Contact: contact@cosygames.app.

## Google Play publication pages

All pages exist in English (root), French (`/fr/`) and Spanish (`/es/`).

| Page | English URL | Purpose |
| --- | --- | --- |
| Privacy policy | `https://cosygames.app/privacy/` | App storage, website hosting, support contact, security and deletion |
| Help and contact | `https://cosygames.app/support/` | Support and Android local-data deletion instructions at `#delete-data` |
| Legal notice | `https://cosygames.app/legal/` | Publisher identity, hosting and resource credits |

Implemented: translated pages, footer navigation, language-preserving links and
local-data deletion instructions. No account-deletion form is provided because
the app does not create accounts. Google Play purchases are active in the internal test release; a transaction has
been tested successfully. The draft policy documents local life packs
and restoration of unlimited lives. No publisher identity or terms of sale are invented.

Before store submission:

- Confirm the publisher's country and legal status, then complete the applicable
  identity, address, contact and registration fields in `_data/publisher.json`.
  A personal Google Play account does not determine the legal status of the site.
- Review publisher and hosting disclosures under the applicable law (including
  hosting telephone details where required). Confirm support mailbox operation,
  its provider, retention criteria and the corresponding privacy wording.
- Review all three translations against the exact release build; remove the
  draft status only after this review. Enable and verify public HTTPS access.
- Add a privacy-policy link or text inside the Android app and the policy URL in
  Play Console. Complete the separate Data safety declaration from the actual
  release behavior, including every SDK; publishing these pages does not replace it.
- Reassess the policy and declarations before changing payments or enabling ads or accounts.

Reference requirements, checked on 28 September 2026:
[Google Play user data policy](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en),
[account deletion](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en),
[French professional website notices](https://entreprendre.service-public.gouv.fr/vosdroits/F31228),
[GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
Legal obligations depend on the publisher's confirmed status and jurisdiction.

No visitor-side JavaScript, analytics, cookies or external font requests.
GitHub Pages may process IP addresses for security as explained in the policy.

## Publication review — 29 September 2026

Public naming confirmed: use **Cosy Games** for the product and the app privacy
policy, **Stefan Cosquer** where the publisher's legal identity is required.
Country: France. The publisher describes their current status as an individual;
do not infer a company, registration number or exemption from commercial duties.
Contact mailbox confirmed operational: contact@cosygames.app, hosted by Gmail.
No personal postal address or telephone has been approved for publication.

The FR/EN/ES drafts now describe active Google Play purchases, local receipts,
Billing diagnostics, Gmail support and children aged 9 and above. The official
Billing release notes document diagnostic logging; the app dependency audit
also found device/system/network context in DataTransport. These texts are not
a claim that the publisher receives gameplay telemetry.

Historical review items were publisher disclosures, support retention and the Play
Data safety declaration. On 6 December the publisher confirmed the current texts.
That approval does not invent missing legal details or authorize publishing a private address.

## Public launch — 6 December 2026

The site describes version 1.0, its five daily game sessions and optional one-time
purchases. Interface and game languages can be chosen independently. The public
Play link is visible as a compact button with the monochrome Google Play logo on all three homepages,
without an arrow or pending-release message,
as requested by the publisher. The store URL is configured centrally. Public
availability remains unconfirmed: keep `play_store_available: false` until the
anonymous listing is verified; this flag controls the structured install URL.
Private publisher details remain unpublished.

## Search discovery — 6 December 2026

- Production allows crawlers through `robots.txt` and advertises `/sitemap.xml`.
  The 12 public HTML pages are indexable; the 404 page and local previews are not.
- Canonical URLs and FR/EN/ES/x-default alternates preserve the correct page type.
- Homepages include factual WebSite/MobileApplication JSON-LD, with no fabricated
  reviews, offers or ratings. The install URL follows `play_store_available`.
- Visible translated questions explain offline use, supported devices and local
  multiplayer. These are ordinary readable HTML, without scripts or hidden AI text.
- `google_site_verification` is a public Search Console verification token for
  the publisher's account. Keep it when updating templates.
- Validate with `JEKYLL_ENV=production bundle exec jekyll build && python3 check.py`.
  The checker rejects accidental noindex, canonical errors and executable scripts;
  it parses the JSON-LD and checks language coverage.
- After deployment, submit `/sitemap.xml` in Search Console and request indexing
  of the three homepages. Submission does not guarantee indexing or a date.
- GEO uses the same crawlable, factual content. No special AI file or ranking
  promise is needed; see [Google's guidance](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

Search Console status checked on 6 December 2026: URL-prefix property
`https://cosygames.app/` verified for the publisher. Google fetched the updated
67-byte robots.txt on 6 December at 16:11 and it allows crawling. Indexing requests
were accepted for all three homepages. The Spanish inspection already reports
that the page is indexed; the new request asks Google to refresh its content.
The sitemap was resubmitted after its initial fetch failure, but a successful
sitemap fetch has not yet been confirmed. Requests do not guarantee an indexing
date or search ranking.
Google generative-search visibility is set to inherited `Include`; no change was needed.
