---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- Mona's editorial notes: `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Review recent relevant updates and keep `site/content/github-info.md` concise, practical, and grounded in GitHub Blog, GitHub Changelog, and Awesome Copilot workflows.

Update `site/content/github-info.md` with short summaries of notable updates from the GitHub Blog, GitHub Changelog, and Awesome Copilot workflows. When an update comes from one of those sources, mention its source and link.

Open a pull request for Mona to review. Use a pull request title that mentions Mona or GitHub Info. Do not write directly to `main`; do not add or modify lock files or workflow files. If no meaningful update is available or the existing content is already current, use the safe-output `noop` instead of creating a pull request.
