---
name: update-github-info
description: Refresh the GitHub Info page with practical, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page useful and current with concise, practical guidance based on official GitHub updates.
strict: true
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
  copilot-requests: write
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers:
      - mona
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making changes. Web-fetch both `https://github.blog/latest/` and
`https://github.blog/changelog/`.

Use the fetched official posts to identify only recent updates that make the
page more useful to developers. Keep the existing structure and Mona's
short, practical editorial style. Do not invent details, repeat material
already covered, or make unrelated edits. Cite each added or changed item with
a direct link to its GitHub Blog or Changelog source.

Edit only `site/content/github-info.md`. If you make a meaningful, source-backed
update, use the configured safe output to open a pull request and request review
from Mona; do not write directly to the repository or merge the pull request.
If there is no useful update, or the sources do not provide enough evidence,
make no changes and call `noop` with a brief reason.
