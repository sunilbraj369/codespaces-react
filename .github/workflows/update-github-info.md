---
name: update-github-info
description: Refresh GitHub information from Mona's notes and GitHub Blog sources, then request review.
intent: Keep site/content/github-info.md accurate and useful using verified information from Mona's notes and GitHub Blog, with changes reviewed before they are published.
strict: true
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[github-info] "'
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
  edit: true
  web-fetch: {}
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub information

Read `notes/mona-notes.md`, then fetch all three sources:
`https://github.blog/latest/`, `https://github.blog/changelog/`, and
`https://awesome-copilot.github.com/workflows/`. Use only information verified
in those sources and Mona's notes; do not invent facts. If the notes are missing
or unreadable, or any page cannot be fetched, call `report_incomplete` with the
missing input and do not create a pull request.

Read `site/content/github-info.md`. Refresh it while preserving its existing
structure and voice. If it does not exist, create a concise page grounded in the
notes and fetched sources. Summarize in your own words and link to the relevant
source pages. Change only this file.

If there is no meaningful, verified update, call `noop` with a brief reason.
Otherwise, use the configured `create-pull-request` safe output to open one
non-draft pull request requesting review from Mona. Include a concise summary
and links to the sources in the pull request description. Never write directly
to GitHub or push changes to `main`.
