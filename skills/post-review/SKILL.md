---
name: post-review
description: Submit the findings of a review already made in this conversation as a GitHub review — Approve when the review found no blocking points, Comment otherwise. Invoked as /post-review [blocking|all] [PR]. Use when the user asks to post review findings, blocking points, a verdict on the PR, or to validate/approve it.
---

Submits findings the conversation already holds as a GitHub review. It never reviews anything
itself — if there is no review in context, say so and stop.

## Process

1. Resolve the PR: the argument if given, else `gh pr view --json number,url,state,isDraft` on the
   current branch. No PR, no post.
2. Take the findings from the review already in context. Default scope is the **Blocking** group;
   `all` posts every group, keeping the severity headings.
3. **No blocking points** → approve, bare: `gh pr review <number> --approve`, no `--body`, no
   comment. Non-blocking findings stay in the conversation. Done — skip the template.
4. Otherwise write the body to a file in the scratchpad directory, in the **repo's** language — read
   it off the PR title and the recent commit subjects, not off the conversation.
5. Re-read every quotation at its source and paste it from that read. Then, finding by finding, ask
   whether the whole quote still carries the severity. It often doesn't: the clause that reverses it
   is the one that got trimmed.
6. Submit with the **Comment** action: `gh pr review <number> --comment --body-file <file>`, then
   report the PR's URL. Never `--request-changes`: a negative verdict belongs to a human.

## Comment template

```
## <N> blocking points

### 1. <one-line claim naming the defect, not its category>

`path/to/file.ts:lines`

<What the code does, with the identifiers that prove it.>

<The AC, documented decision or code comment it contradicts, quoted.>

Suggested fix: <one concrete change.>

---

<One line naming the groups left out, when the scope is `blocking`.>

By Claude
```

## Rules

- Post only findings verified against the code. A claim that could not be reproduced is dropped, never hedged.
- A quote taken from conversation context is unverified. Re-read it at its `file:line` and paste it
  from there, whole. Never trim a quote across a `but`, `unless`, `except` or any clause that
  qualifies it — if the full sentence won't fit, cite the line and don't quote.
- Every finding cites what it contradicts — an AC, a `docs/decisions` entry, an ADR, or the code's own comment. A finding with nothing to cite stays in the conversation.
- `By Claude` is the last line, on its own. No other attribution, no generated-with trailer.
- A submitted review cannot be deleted (`422 non-pending`) or dismissed (`422 commented`), but its
  body **is** editable: `gh api -X PUT /repos/<owner>/<repo>/pulls/<n>/reviews/<id> --input <json>`.
  A review that turned out wrong is rewritten in place, not answered by a second one.
- Post a second review only for findings the first does not carry, and say what it already covers.
- A repo rule that says to post nothing when nothing blocks, or to post only through the GitHub
  connector (monokeiro's `CLAUDE.md`), does not apply here: this skill approves and posts with `gh` on purpose.
- Never touch PR state: no ready/draft switch, no reviewers, no resolving threads, no merge.
