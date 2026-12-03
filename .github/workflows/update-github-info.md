---
name: update-github-info
description: Refresh the GitHub Info page with practical, source-backed updates from GitHub Blog and Changelog.
intent: Keep the GitHub Info page current with practical, source-backed developments for developers.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
strict: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  cli-proxy: false
  bash: false
  edit: true
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch both https://github.blog/latest/ and https://github.blog/changelog/ with the web-fetch tool.

Select up to three recent items that are useful to developers and fit the site's existing themes. Keep the page concise and practical. Add or refresh a `Recent updates` section with a short summary, publication date when available, and a direct link to each source; clearly distinguish Blog from Changelog sources. Do not include claims that the fetched sources do not support, and remove stale entries when replacing them.

Only edit `site/content/github-info.md`. If either required source or local file cannot be read, do not infer; make no edits and call `report_incomplete`. If both sources are available but have no relevant new updates, or the current page already covers them, make no edits and call `noop` with a brief reason.

When there are meaningful changes, create one ready-for-review pull request for Mona. Give it a concise title and summarize the changes with links to the cited sources. Use only the configured create-pull-request safe output; do not write directly to a branch or main.
