# Claude Code — memory file examples

Four real (sanitized) examples of the **file-based memory** that
[Claude Code](https://claude.com/claude-code) can keep per user — plus the hook that auto-loads one
of them on every turn, an explanation of how the memory system works, and how to adapt it all for
yourself.

Personal details have been replaced with placeholders, mainly `[name]` and generic paths.

---

## What is Claude Code memory?

Claude Code can keep a persistent, file-based memory that survives across sessions. It lives in a
folder like:

```
~/.claude/projects/<project-slug>/memory/
```

Inside that folder there are two kinds of thing:

- **`MEMORY.md`** — a lightweight **index**: one line per memory file. This index is loaded into
  context at the start of **every** session, so Claude always knows *what* memories exist (without
  paying to load them all).
- **One `.md` file per topic** — the actual content. These are read **on demand**, only when the
  topic is relevant, which keeps the per-turn token cost low.

Each memory file begins with YAML frontmatter:

```markdown
---
name: <short-kebab-case-slug>
description: <one-line summary used to decide relevance during recall>
metadata:
  type: user | feedback | project | reference
created: YYYY-MM-DD
---

<the fact / instructions. Cross-link related memories with [[their-name]].>
```

The `type` field roughly means:

| type | meaning |
| --- | --- |
| `user` | who you are (role, preferences, background) |
| `feedback` | how you want Claude to work |
| `project` | ongoing work, goals, constraints |
| `reference` | pointers to resources — or, as here, a reusable procedure |

`[[double-bracket]]` tokens cross-link one memory to another by its `name`.

---

## The four files

### `working-preferences.md` · type `feedback`

Response-style rules: language, tone, answer depth, formatting, and honesty rules such as "never
claim an action you did not perform" and "look it up, don't guess". Most carry the date and the
mistake that produced them. This one is **always on** — a hook injects it into context every turn, so
every reply follows it without the file having to be re-read. See
[the hook section](#auto-loading-one-memory-file-on-every-turn) for the exact config.

### `coding-standard.md` · type `feedback`

Git workflow and commit-message conventions: real clones over the web uploader, one logical change
per commit, verify-then-cite-the-evidence, signed commits, and a "write every commit like it
matters" register rule with worked examples.

It exists as a **separate file for a token-cost reason**, and that is the interesting part. These
rules originally lived inside `working-preferences.md` — which, because of the hook above, is paid
on *every* turn. That meant ~700 tokens of git conventions were being loaded into conversations
about football fixtures. Splitting them out means the coding standard costs one small file read at
the start of a coding session, and nothing at all otherwise. The file is written to be **entirely
self-contained** so that one read is genuinely all it takes.

### `memory-standard.md` · type `feedback`

How the memory itself is maintained: what deserves to be written down, one home per fact, when a
topic earns its own file, how to archive, and how long an index line may be.

It was split out of `working-preferences.md` for the same token-cost reason, after a failure worth
knowing about: the auto-loaded file had grown until the hook's output passed a **size cap**, and
Claude Code replaced it with a 2 KB preview. Roughly 10 KB of rules stopped reaching the model, with
no error. See the caveats in [the hook section](#auto-loading-one-memory-file-on-every-turn).

### `commands.md` · type `reference`

Defines custom **hashtag commands** — short tokens you can type inside any prompt to trigger a
predefined behavior:

| command | what it does |
| --- | --- |
| `#disable memory` / `#enable memory` | temporarily ignore all memory (e.g. when asking on behalf of someone else), then restore it |
| `#report` | print a token-cost report of every memory file |
| `#backup` | snapshot the whole memory folder via a backup script, into a cloud-synced directory |
| `#share <format> [with/without N]` | export the current conversation to a self-contained HTML/PDF |
| `#cost [last N]` | show what each prompt in this session cost in tokens, read from the transcript |
| `#sync [dry-run]` | update a sanitized copy of the memory for another AI tool, with a leak check |
| `#speak on / full / off / last` | read replies aloud with a local voice (done by hooks, so it costs no tokens) |

Most of these "commands" are **not code** — they are just natural-language instructions that Claude
recognizes and follows. No plugin, no config change: Claude reads the memory file and acts on it.
`#share` and `#cost` are the exceptions: each embeds a script (see below). `#speak` is described only;
its hook scripts are not in this repo.

---

## Why is there a whole script inside `#share`?

`#share` runs **actual code** — it renders the conversation to HTML and
drives headless Chrome to produce a PDF. The full Python engine is embedded, verbatim, inside the
memory file. That looks strange for a "memory note", so here is the reasoning:

1. **Memory files are instructions, not an installed program.** There is no package to
   `pip install` and no repo to clone. The only durable place this procedure can live is the memory
   file itself.

2. **It used to depend on an external file — and that was fragile.** An earlier version pointed
   `#share` at a "reference implementation" script sitting in an *unrelated* project folder. That
   coupled a general-purpose command to one random project: move or delete that folder and `#share`
   silently breaks.

3. **Embedding makes the command self-contained.** By pasting the complete, known-good engine into
   the memory file, the command depends on nothing external. Each time `#share` runs, Claude:
   1. writes a fresh copy of the embedded script into the session's scratchpad (a temp dir),
   2. fills in *this* conversation's data,
   3. runs it to produce the file in `~/Downloads`,
   4. discards the script — nothing is left behind in any project folder.

4. **Why embed the code instead of just describing it?** The script has correctness-sensitive
   details: single-page PDF pagination, print-color CSS, base64 image embedding, and
   turn-include/exclude logic. Re-deriving all of that from a prose description on every run would
   drift and break. Storing the exact code makes the memory file the **single source of truth**, so
   every export comes out consistent.

`#cost` embeds its script for the same reasons. It only reads the session transcript that Claude Code
already keeps on your disk, and it needs nothing beyond the Python standard library.

In short, it is a **"memory-as-template" pattern**: the prose explains *when and how* to run it; the
embedded code guarantees *exactly what* runs.

```mermaid
flowchart LR
    A["commands.md<br/>(embedded engine)"] -->|you type #share| B["Claude writes a fresh<br/>script to scratchpad"]
    B --> C["fills in this<br/>conversation's turns"]
    C --> D["runs it: HTML +<br/>headless-Chrome PDF"]
    D --> E["saves to ~/Downloads"]
    D --> F["discards the script<br/>(nothing left behind)"]
```

---

## Auto-loading one memory file on every turn

Memory files are normally read **on demand** — Claude opens one when it looks relevant. That is the
right default for topic files, but it is the wrong default for response-style rules: by the time
Claude decides the rules are relevant, it has usually already written a reply that ignores them.

The fix is a **hook**. Claude Code can run a shell command at defined lifecycle events, and the
`UserPromptSubmit` event fires *before* Claude sees the prompt. Anything the command prints as
`additionalContext` is prepended to that turn's context. Pointing it at `working-preferences.md`
makes the rules unconditional: they arrive with every single prompt, before a reply exists.

This lives in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq -Rs '{hookSpecificOutput:{hookEventName:\"UserPromptSubmit\",additionalContext:(\"# Working preferences (auto-loaded each turn)\\n\\n\"+.)}}' \"/Users/[name]/.claude/projects/-Users-[name]/memory/working-preferences.md\" 2>/dev/null || true",
            "statusMessage": "Loading working preferences"
          }
        ]
      }
    ]
  }
}
```

Reading it left to right:

- **`jq -Rs`** reads the file as one raw string (`-R` raw input, `-s` slurp the whole thing) instead
  of trying to parse it as JSON. Markdown is not JSON, so this matters.
- The filter wraps that string in the `hookSpecificOutput` / `additionalContext` shape Claude Code
  expects, prefixing a heading so the injected block is clearly labelled in context.
- **`2>/dev/null || true`** is the safety valve, and it matters because this command runs on
  *every* prompt: if `jq` is missing or the filter errors, the hook stays silent and the turn
  proceeds normally instead of every prompt surfacing an error. (Worth knowing: with jq 1.7 a
  *missing file* isn't an error at all — it still emits valid JSON whose `additionalContext` is
  just the heading with nothing after it. So a wrong path fails quietly in both senses: no error,
  and no rules. If your preferences suddenly stop being followed, check this path first.)
- **`statusMessage`** is what the UI shows while the hook runs.

Requirements and caveats:

- **`jq` must be installed** and on the PATH (`brew install jq`, or your package manager). Nothing
  else is needed — no plugin, no extension.
- **Use an absolute path.** Hooks do not run in a predictable working directory.
- **You pay for this file on every turn.** That is the whole trade: unconditional rules in exchange
  for a fixed per-turn token cost. Keep the auto-loaded file *short*, and push anything
  situational into an on-demand file — this is exactly why `coding-standard.md` and
  `memory-standard.md` were split out.
- **There is a size cap, and passing it is silent.** When this file grew too large, the hook output
  was swapped for a 2 KB preview and most of the rules never arrived. If Claude starts ignoring
  rules near the end of the file, check its size.
- **It loads the file, it doesn't force obedience.** The content still has to be written as clear
  instructions.
- **It cannot be turned off mid-turn.** A `#disable memory` style command can stop Claude *using*
  the rules, but the hook has already injected them before the prompt was seen. Genuine
  token-level opt-out would mean making the hook conditional.
- **`settings.json` may hold secrets.** Real files often contain MCP server API keys — publish or
  share only the `hooks` block, never the whole file.

The same pattern generalizes: any file you want unconditionally present (a profile, a house style
guide, an index) can be injected this way, and multiple hook entries can run at the same event.

---

## How to use these files yourself

1. **Find your memory folder** — typically `~/.claude/projects/<project-slug>/memory/`. If you do
   not have one yet, create the folder and an empty `MEMORY.md`.
2. **Copy in the file(s)** you want.
3. **Replace the placeholders** — swap every `[name]` for your own, and fix the machine-specific
   paths in `commands.md` (the `#backup` script path, the scratchpad path and `PROJ` in the `#cost`
   script) to match your system.
4. **Register each file in `MEMORY.md`** with a one-line pointer, for example:
   ```
   - [Commands](commands.md) — hashtag commands you can type in a prompt
   ```
5. **Decide how `working-preferences.md` loads.** Either add the
   [`UserPromptSubmit` hook](#auto-loading-one-memory-file-on-every-turn) so it is injected every
   turn, or, more cheaply, just list it in `MEMORY.md` so Claude is aware of it and reads it early
   in a session.
6. **Start a fresh session and test** — e.g. type `#report`, or check that your response-style rules
   are being applied.

---

## Notes & caveats

- These are one person's customizations. Treat them as a **starting point**, not a spec — adapt the
  rules and commands to your own workflow.
- Some behaviors depend on the harness/version — for example the `#disable memory` note about the
  index being pre-loaded before a turn, and the exact hook output schema. Your setup may differ;
  check the current hooks documentation if the injection does not appear.
- Everything here is sanitized: no real names, emails, keys, or private paths. `[name]` is a
  placeholder — replace it with your own.
- **Do not put your own memory folder in git.** It accumulates credentials, personal details and
  private context; see the warning in `#backup`. This repo is a hand-curated, sanitized subset,
  not a backup.

---

## License

[MIT](LICENSE) — copy these files, adapt them, no attribution required.
