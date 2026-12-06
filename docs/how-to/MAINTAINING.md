# Keeping the how-to guides current

For whoever prepares a release. This page is for maintainers, not readers.

## Release checklist line

- [ ] If this release changes a screen, label or step that a guide in `docs/how-to/` covers, update the guide and its screenshots in `media/screenshots/how-to/`, and set its **Last checked against app version** line to this release.

## Rules to keep

- Describe the released apps only. Check each step in the released app, and say which platform where they differ.
- Screenshots come from a test account with test data: no real names, emails, precise personal locations or tracks.
- Keep the safety framing on any guide that touches conditions, closures, access, weather or avalanche forecasts, and link to [What a plan does not do](../how-planning-works.md#what-a-plan-does-not-do) instead of rewording it.
- The apps, the store listings and `https://alpinewise.github.io/` must not link to these guides, because this repository carries the Ko-fi button. Guides may link to each other and to the other docs here.
- Do not add internal design details, code, endpoints, model or provider names, or admin features.
