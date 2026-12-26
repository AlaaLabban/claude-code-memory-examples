---
name: memory-standard
description: How memory files themselves are written and organised — what to record, where it goes, splitting, archiving and index limits; read before creating or restructuring any memory file
metadata:
  node_type: memory
  type: feedback
created: 2026-08-25
---

**How the memory system itself is maintained.** Read this file before you **create, split, archive or restructure** a memory file, or before editing `MEMORY.md`. Skip it entirely on turns that only *read* memory or that don't touch it at all.

> 🌳 **Why this is its own file — the same reason as [[coding-standard]].** [[working-preferences]] is injected into *every* turn by a `UserPromptSubmit` hook. These rules are needed only when memory is being **written or reorganised**, so keeping them in the parent taxed every ordinary conversation with ~5,700 characters it had no use for — and by 2026-08-25 it had pushed the hook's output past its own size cap, so roughly 10 KB of preferences were being **replaced by a 2 KB preview and never reaching context at all**. That is a **load-cost** split, not a size one (see the ⚖️ tie-break below). **Do not fold this back into [[working-preferences]]**, and keep the parent's mention to one line plus a link. _(split out 2026-08-25)_

---

- **Don't over-create memory files — but DO give a real sub-topic its own file.** Before making a *new* `.md` file, check whether an existing file already covers the topic and update there instead. Only create a new file when the fact genuinely doesn't belong in any existing one.
  - **🌳 The sub-topic exception — this is the intended shape, not a violation.** When a topic grows a **distinct, nameable sub-topic**, that sub-topic **gets its own file**, and the parent keeps **only a one-line mention plus a `[[link]]`** — never a copy of the detail. Example: a home-server file is the box, with "networking" and "media" hanging off it as files of their own; any new self-hosted service gets its own file the same way. **Rules for the split:** split on a **sub-topic boundary you can name**, never on size or date (⛔ no `foo-part2.md`, no `foo-2026-09.md`); the child owns the detail; the parent's line says *what it is and when to open it*, not what it contains; cross-link both ways. _(added 2026-08-25)_
  - **⚖️ Tie-break with the 📐 rules below — they read like they conflict, but they act on different axes.** *Topic* decides **which file** a fact goes in; *size* decides **what shape** it takes once it's in there. So a file being big means **trim, rewrite lean, or archive** it — it does **not** mean chopping one topic into two live files, which lets both copies drift. In one line: **split by sub-topic, never by size.** A new file is right when (a) it's a genuinely distinct topic or a named sub-topic, or (b) the content would be **auto-loaded on every turn** while only being needed sometimes. _(added 2026-08-25)_
- **Cross-link memories both ways:** when creating or updating a memory, scan the index for related files and add `[[name]]` links in *both* directions — new file links out, and each related existing file gets a reciprocal link back. Treat this as a required step before finishing, not optional.
- **Date-stamp every memory:** every memory file records its creation date in frontmatter as `created: YYYY-MM-DD`. When you later *edit* a memory, stamp the specific section you changed — append `_(edited YYYY-MM-DD)_` right after the edited line or paragraph, not a single file-wide date. This leaves an audit trail of when each fact was first added vs. later revised. _(added 2026-07-03)_
- **📏 DON'T LOG SESSIONS — log only what went wrong.** Write to a memory file when something **failed, surprised you, is a caveat, or is a decision that must not be re-litigated**, and write it in **a few lines**, not a transcript. ❌ Never record: what was asked, what landed, scorecards, status snapshots, counts, disk figures, version numbers, or step-by-step narratives — all of it is queryable live and stale within days. ✅ Do record: traps, API quirks, a mistake + its fix, standing instructions, settled decisions, and facts you *can't* query (why-we-chose-X, where a credential lives). **Test each line: "would a future session waste time or break something without this?"** If no, drop it. _(added 2026-08-20 — one project file had grown to 49k tokens, 12.5× in 13 days, almost entirely session logs)_
- **📐 KEEP MEMORY FILES SMALL — the structural rules that stop the bloat coming back.** _(added 2026-08-20, after four files were rewritten from 83k → 21k tokens; the 📏 rule above governs what you write, these govern where it goes.)_
  1. **EDIT IN PLACE, never append a new dated section** when an existing section covers the topic. Appending is what turned four files into chronological logs — each session added its own block instead of updating the one already there.
  2. **Corrections REPLACE, they don't accumulate.** Fix the wrong line and note the correction in one clause. ⛔ Never leave a wrong-then-right chain ("X ~~was Y~~ → actually Z, superseded by W") — keep the current truth plus, if the mistake is instructive, a one-line lesson.
  3. **ONE HOME PER FACT.** If it belongs in another file, put a pointer there, not a copy. Duplicated write-ups drift and both go stale.
  4. **When a project or task CLOSES, its log stops being memory.** Move the outcome to one line and archive or delete the narrative. Closed items leave the to-do list immediately — with their write-up, not just their heading.
  5. **A live memory file over ~5,000 tokens is a smell; over ~10,000 it needs action.** The fix is **archiving or rewriting the log lean, NOT splitting** — see the ⚖️ tie-break above. **Archive pattern:** rewrite the live file lean → rename the old one `<name>-archive-YYYY-MM.md` with `status: archive` and a "don't read by default" header → **leave it OUT of `MEMORY.md`** so it never auto-loads. _(edited 2026-08-25)_
  6. **The `MEMORY.md` index line is paid on EVERY turn** — keep each under **~250 chars**. It says what the file is and which dangers it holds; it is not a summary of the file. _(tightened from ~600 to ~250 on 2026-08-25 — the index had reached 26 KB and was being silently truncated past ~24.4 KB; one entry alone was 10,239 chars. Rewritten to 6.6 KB the same day.)_

---

**Why:** these rules were all learned from real damage — an unnecessary file, a one-way link, a project file reaching 49k tokens of session logs, and the index hitting 26 KB and silent truncation.

**How to apply:** before writing, ask *"would a future session waste time or break something without this?"* — if no, drop it. Before creating a file, check whether one already covers the topic. After writing one, wire reciprocal `[[links]]` and date-stamp the section you changed. Run **#backup** before any restructuring and **#report** periodically to catch drift early.

Related: [[working-preferences]] (the parent — response behaviour lives there), [[coding-standard]], [[commands]] (#report, #backup).
