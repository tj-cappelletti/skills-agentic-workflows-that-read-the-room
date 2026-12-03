---
name: update-github-info
description: Refresh the GitHub Info page with practical, source-backed updates from GitHub Blog, Changelog, and Awesome Copilot.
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
    - awesome-copilot.github.com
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

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use the web-fetch tool to fetch all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select up to three current items that are useful to developers and fit the site's existing themes. Prioritize recent posts from GitHub Blog and Changelog; from Awesome Copilot, select practical workflow examples. Keep the page concise and practical. Add or refresh a `Recent updates and workflows` section with a short summary, publication date when available, and a direct link to each source; clearly identify whether each item is from the Blog, Changelog, or Awesome Copilot workflows. Do not include claims that the fetched sources do not support, and remove stale entries when replacing them.

Only edit `site/content/github-info.md`. If any required source or local file cannot be read, do not infer; make no edits and call `report_incomplete`. If all sources are available but have no relevant updates or workflow examples, or the current page already covers the useful material, make no edits and call `noop` with a brief reason.

When there are meaningful changes, create one ready-for-review pull request for Mona. Give it a concise title and summarize the changes with links to the cited sources. Use only the configured create-pull-request safe output; do not write directly to a branch or main.
