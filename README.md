# Betting Corner

The articles published in the **Betting Corner** of 365SDX (app and weekly newsletter).

This repository holds **only** the articles, on purpose: the server reads it with a read-only
token, and that token can see nothing else of the organization.

## How to publish

1. Add a Markdown file to `Betting_Articles/` (copy `Betting_Articles/_TEMPLATE.md`).
2. Push to `main`.
3. Within 30 minutes it is live at `app.365sdx.com/betting-corner`, and the newest article goes
   in the next newsletter.

Editing a file updates the article. Deleting a file, or setting `status: draft`, takes it down.

## The format

```markdown
---
title: The Importance of Understanding the Odds   # required
type: article                                      # required
date: 2026-12-18                                   # optional: publication date
slug: understanding-the-odds                       # optional: the URL; from the file name otherwise
status: draft                                      # optional: draft = not published
---
# The Importance of Understanding the Odds

Introduction…

## Summary
One or two paragraphs. This is what the newsletter sends and what the article page shows first.

## Next section
…
```

- **Required:** `type: article`, a title, and a `## Summary` section that is not empty. A file
  missing any of them is not published, and the sync log says why.
- Supported: `##` and `###` headings, paragraphs, `-` and `1.` lists, `>` quotes, `**bold**`,
  `*italics*`, `[links](https://…)`, and formulas between dollar signs, like `$0.8*100 - 0.2*150=50$`.
  Amounts such as `$100` stay as money.
- Files whose name starts with `_` (like the template) and this README are never published.
