---
name: opensource
description: Work through Jankees' open source board (github.com/users/jankeesvw/projects/2) one item at a time, In Progress first and then Todo, until each is merged, fixed or closed. Use for "/opensource", "laten we open source werk doen", "wat staat er op het board", "pak het volgende item van het board".
---

# Work through the open source board

The board at https://github.com/users/jankeesvw/projects/2 holds every issue and PR from Jankees' public repositories. It is filled every hour by the GitHub Action in `jankeesvw/project-sync` (see its README). The columns are a Status field:

| Status | Meaning | Option id |
|---|---|---|
| Triage | Not looked at yet | `f75ad846` |
| Todo | Jankees wants to work on this | `9c059616` |
| In Progress | Actively being worked on | `47fc9ee4` |
| Done | Closed or merged | `98236657` |

This skill only works the Todo and In Progress columns. Triage is Jankees' own call: never move items out of Triage on your own.

Talk to Jankees in Dutch. Everything written on the board itself (field names, descriptions, README) stays in English.

## 1. Show the queue

```bash
gh project item-list 2 --owner @me --limit 1000 --format json --jq '
  [.items[] | select(.status == "In Progress" or .status == "Todo")]
  | sort_by(if .status == "In Progress" then 0 else 1 end)
  | .[] | "\(.status)\t\(.content.type)\t\(.content.repository)#\(.content.number)\t\(.["created by"])\t\(.content.title)"'
```

Present it as a short numbered list: In Progress first (that work is already started, finish it before starting something new), then Todo. Mark which items were created by someone else and which by Jankees, and mention linked pull requests (`.["linked pull requests"]`) for issues, because an issue with an open PR is really a PR review. Then propose which item to take first and why, and wait for Jankees to pick.

## 2. Work one item

Use the full `owner/repo` everywhere. Work in the repo at `~/Documents/github.com/<owner>/<repo>` (clone it there if it is missing) or in a worktree next to it: `~/Documents/github.com/<owner>/<repo>-<branch>`.

When you start on a Todo item, move it to In Progress so the board shows what is being worked on:

```bash
gh project item-edit --project-id PVT_kwHOAAKPys4BlSPJ --id <item-id> \
  --field-id PVTSSF_lAHOAAKPys4BlSPJzhj_sUY --single-select-option-id 47fc9ee4
```

The item id is the `.id` field (`PVTI_...`) from the list in step 1.

Then, depending on what the item is:

- **PR by someone else** (or an issue whose linked PR is by someone else): run the `review-pr` skill on it (`/review-pr <nr>` in `<owner>/<repo>`) and follow it completely, including its security review, VM testing and its rule that nothing is merged, commented or closed without an explicit yes.
- **PR by Jankees**: find out what is still missing. Check `gh pr view`, `gh pr checks` and whether it still merges cleanly with the default branch. Fix what blocks it (failing CI, conflicts, open review comments) on the PR branch, push, and ask whether to merge. Match the repo's merge style from `git log`.
- **Issue by someone else**: read it with `gh issue view <nr> --repo <owner>/<repo> --comments`. Judge it the way `review-pr` judges features: is the problem real beyond one setup, does it fit the project's scope? Reproduce a bug on the default branch before fixing it (anything touching the desktop or Omarchy goes in a review VM, as `review-pr` describes). If it should be fixed, fix it on a branch and open a PR that closes the issue. If it should not, write a draft reply and propose closing it.
- **Issue by Jankees**: it is his own todo. Ask what he has in mind if the issue is thin, otherwise implement it on a branch and open a PR.

## 3. Finish the item

An item is done when it is merged, fixed or closed. Closing an issue or merging a PR moves it to Done on its own, through the board's built-in workflows and the hourly sync. Do not set Done by hand.

If an item is stuck (waiting on the contributor, needs hardware you do not have, Jankees wants to park it), say so and ask whether it should stay in In Progress or go back to Todo.

Then show the queue again (step 1) and offer the next item.

## Rules

- Never post anything public without an explicit yes for that specific text: no PR or issue comments, reviews, merges or closes. Write the text in the chat first, wait for approval, then post. Approval to merge is not approval to comment, and the other way around.
- Comments are written the way Jankees writes: one or two short sentences, plain language, no bullets, no em-dashes, no thanks up front, no summary at the end. In English when the thread is in English.
- Opening a PR from your own branch on Jankees' repo is fine once he agreed to the fix; pushing to someone else's PR branch is not without asking.
- Moving an item between Todo and In Progress on the board needs no approval. Anything touching Triage or Done does.
- One item at a time. Do not start the next item while the current one still waits on a decision from Jankees.
