---
name: update-github-info
description: Refresh the GitHub Info page with practical, sourced updates from the GitHub Blog, Changelog, and Awesome Copilot workflows.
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
  fallback-models:
    - claude-sonnet-5
model: claude-haiku-5.5
model-routing: false
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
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
making changes. Web-fetch `https://github.blog/latest/`,
`https://github.blog/changelog/`, and
`https://awesome-copilot.github.com/workflows/`.

Use the fetched sources to identify only recent updates that make the
page more useful to developers. Keep the existing structure and Mona's
short, practical editorial style. Do not invent details, repeat material
already covered, or make unrelated edits. Cite each added or changed item with
a direct link to its GitHub Blog, Changelog, or Awesome Copilot workflows source.

Edit only `site/content/github-info.md`. If you make a meaningful, source-backed
update, use the configured safe output to open a pull request and request review
from Mona; do not write directly to the repository or merge the pull request.
If there is no useful update, or the sources do not provide enough evidence,
make no changes and call `noop` with a brief reason.
