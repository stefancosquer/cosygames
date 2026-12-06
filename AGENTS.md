# Website development

- This public repository contains only the Cosy Games website. Never copy the
  private app repository, its Git history, game dictionaries, APKs or user data here.
- Read README.md before editing. Use Jekyll with the locked Ruby dependencies.
- Keep English, French and Spanish content in sync. Preserve the locale when
  switching between home, privacy, support and legal pages.
- Keep the monochrome, responsive design, system theme, local fonts and SVG
  miniatures. The editorial website can scroll vertically; no animation is needed.
- The game illustrations match the app home screen, including the words used in
  each language. They are decorative, not screenshots of real saved games.
- No analytics, cookies, third-party scripts or fabricated store/download links.
- Never describe the privacy policy as reviewed while publication_reviewed is false.
- Do not infer or publish the publisher's personal details. Use only explicitly
  confirmed public details in _data/publisher.json. The publisher requested removal of visible Preview/Draft banners on 2 October
  2026. Keep the pending checks documented in README.md and do not set
  publication_reviewed to true merely because these banners are hidden.
- After edits, run bundle exec jekyll build, python3 check.py, and inspect affected
  layouts in the browser. Do not add Flutter dependencies to this repository.
- Every push to main deploys the site after validation; PRs never deploy. Publish
  only build/site/. Do not commit build output, installed gems or caches.
- Communicate in French and distinguish local checks from public deployment.

- Publisher editorial approval was explicitly confirmed on 6 December 2026.
  Keep production pages indexable with `publication_reviewed: true`; local previews
  and 404 remain noindex. This is not a legal certification. Do not invent missing
  publisher details. Preserve the public Search Console verification token.
- JSON-LD is non-executable metadata and is allowed; do not add invented reviews,
  ratings or offers. Keep it consistent with visible FR/EN/ES content.
