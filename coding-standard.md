---
name: coding-standard
description: How [name] wants code written and shipped — git workflow and commit-message conventions; read this before writing or committing code
metadata:
  node_type: memory
  type: feedback
created: 2026-08-07
---

**How we write and ship code, on every project.** Read this file at the start of any session that will write, change or commit code. Skip it entirely otherwise.

> ⚠️ **This file is deliberately standalone and deliberately self-contained.** It was split out of [[working-preferences]] on 2026-08-07, because working-preferences is auto-loaded into *every* turn — so keeping the coding rules there taxed every non-coding conversation with ~700 tokens it had no use for. **Do not fold this back into working-preferences, and do not add a `[[wiki-link]]` to any project file here.** The whole point is that establishing the standard costs one small file read, never a large project file. Commit links below go to GitHub, which is a browser link, not a memory read — you never need to open a project memory to apply this standard.

---

## Why this matters

The public git history is a **portfolio artifact** — recruiters and technical reviewers scroll it. Treat the log as something people read, not a private scratchpad.

## Workflow — always real git, never the web uploader

- Work from a **real local clone**, then `commit` → `push`. Never GitHub's web upload UI: a history of "Add files via upload" / "Delete <folder>" reads as *not knowing git* to any technical reviewer, and it can't be cheaply undone once it's there.
- **One logical change per commit.** Don't bundle unrelated fixes into one commit; don't split one coherent change across three.
- **Verify before committing** — build it, run it, hit the endpoint, measure the thing. Then cite that evidence in the message. This is a large part of what makes a commit read as professional rather than hopeful.
- Commits are **signed and must show `Verified`** on GitHub. Note that a signing key is a *separate key type* from an authentication key — an SSH key that authenticates pushes will still leave commits "Unverified" until it is also added at `github.com/settings/ssh/new` as a **Signing Key**.
- `includeCoAuthoredBy: false` is set in `~/.claude/settings.json` so commits attribute to the author alone. ⚠️ Each machine has its own settings file — a second machine running Claude Code needs the same setting. (Note this is purely about the log's appearance: GitHub credits co-authored commits to *both* parties, so the trailer never costs you contributions.)

## Message format

- **Subject:** imperative mood ("Fix…", "Rename…", "Give…"), capitalised, **no trailing period**, ≤ ~72 characters. It names the **change and its effect**, never the file touched — "Fix the Docker image never initialising", not "update app.py".
- **Body:** blank line after the subject, hard-wrapped at ~72 characters. Lead with **the problem and why it mattered** — the observable symptom, the measurement, the device it was seen on — *then* what changed, *then* how it was verified. A reader should understand the bug before they read the fix.
- **Secondary changes** go in a bullet list, introduced by `Also:` when they hang off a primary change.
- **Concrete numbers over adjectives.** "4 × 92px min-width plus gaps exceeds the remaining width" beats "the buttons didn't fit". "1,915, not 2,354" beats "fixed a wrong count".

## 🎩 Register — write every commit like it matters, however small the change

_Added 2026-08-07: terse, throwaway commit descriptions were the thing to fix — every message should read as a professional update, even for a tiny change._

**Banned:** "small fix", "minor tweak", "typo", "update stuff", "misc changes" — and bare subject-only commits on anything non-trivial.

A one-line CSS `padding` change still earns a full message. The exemplar is a commit titled *"Give the header the same horizontal gutter as main on phones"*: it spends two paragraphs establishing that the header had `padding: 14px 0 12px` while `main` had `padding: 0 16px 60px`, that this left the mode buttons flush to the screen edge below 560px while everything under them sat inset by 16px, which device it was reported on, and that once the gutter applied, four buttons no longer fit one row and needed a two-column grid below 430px. That is a trivial diff reading as serious engineering.

**The elevation comes from craft and precision, never from exaggeration.** State exactly what the change does, in full professional prose, with the reasoning and evidence that make a small change look considered. Do **not** inflate scope, invent an impact it didn't have, or dress a cosmetic tweak as an architectural improvement — a reviewer reads the message and then the diff, and any mismatch between them is what they'll remember. Overselling is the one thing that would undo the whole effect.

## Reference commits to imitate

Real examples of the above, in the author's own repo — open them in a browser if you want the full text; no memory file needed.

- [`ec65e45`](https://github.com/AlaaLabban/alwird-arabic-wordle-solver/commit/ec65e45) — bug, evidence, root cause. Explains that a container reported *healthy* while serving an empty app, why gunicorn never ran the `__main__` block, and how the fix was confirmed by re-testing the broken build against the new health check.
- [`919a40c`](https://github.com/AlaaLabban/alwird-arabic-wordle-solver/commit/919a40c) — a rename with an explicit scope boundary ("user-visible strings only — every internal field name is unchanged"), which tells a reviewer what *isn't* at risk.
- [`69943b9`](https://github.com/AlaaLabban/alwird-arabic-wordle-solver/commit/69943b9) — the small-change exemplar described above.

---

Related: [[working-preferences]], [[memory-standard]], [[commands]].
