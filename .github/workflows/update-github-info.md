---
name: update-github-info
description: Propose practical, source-backed updates to the GitHub Info page for Mona to review.
intent: Keep the GitHub Info page useful to developers with concise guidance grounded in recent official GitHub updates.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
network:
  allowed:
    - github.blog
    - github.com
tools:
  bash: false
  edit: true
  web-fetch: true
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers:
      - mona
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the existing `site/content/github-info.md`. Fetch both:

- https://github.blog/latest/
- https://github.blog/changelog/

Use the [Awesome Copilot workflow gallery](https://awesome-copilot.github.com/workflows/) only for supplementary inspiration; it is not an authoritative source for factual claims. Base every proposed fact on the official Blog or Changelog pages above and link the specific source in the page.

Choose only recent developments that give developers practical GitHub guidance. Keep additions short, preserve the page's useful existing content and structure, and do not invent details or make unsupported claims. Edit only `site/content/github-info.md`.

If neither page supports a useful, non-duplicate update, use `noop` with a brief reason. If either required page cannot be fetched or the notes/page cannot be read, use `report_incomplete` and do not edit or open a pull request.

When there is a worthwhile change, use the configured `create-pull-request` safe output to open one non-draft PR for Mona. Give it a concise title and body explaining the practical update and linking its Blog or Changelog sources. Do not write to GitHub directly or modify any other file.
