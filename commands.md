---
name: commands
description: "Hashtag commands [name] can type in a prompt to trigger special behaviors (#disable memory, #enable memory, #report, #share, #backup, #cost, #sync, #speak)"
metadata: 
  node_type: memory
  type: reference
created: 2026-07-03
---

Commands [name] can type in any prompt. **Case-insensitive**; the token can appear anywhere in the message.

### #disable memory
Act memory-blind for the rest of the session: don't read any memory file, don't use
recalled facts, don't create/update memories. Answer as if no memory exists. For asking
on behalf of a friend, or any answer that shouldn't be shaped by [name]'s profile.
**Caveat:** the always-loaded index + `working-preferences.md` (~1,028 tokens) are injected
*before* the prompt is seen, so they're already in context on the turn this is invoked —
this suppresses *use*, not the initial load. True token-level non-loading needs a hook
tweak (not yet set up). Undo with **#enable memory**. [[working-preferences]]

### #enable memory
Resume normal memory behavior for the session (undoes #disable memory).

### #share `<format>` [without `<n,…>`] [with `<n,…>`]
Export the **current conversation** as a self-contained, shareable file: faithful full
reply text, all tables, every interactive diagram rebuilt as inline SVG, and any images
embedded as base64 — with [name]'s **private profile/memory references stripped out** (drop
the "I checked your profile…" asides and "no memory files changed"/"saved a memory note"
notes; keep the 🌟 Ok [name] openers, they're the point).

**Fully self-contained — no dependency on any other project's files.** Earlier versions of
this command pointed at a "reference implementation" living in `~/nanoblock-shelf/`
(an unrelated project folder); [name] flagged that as bad (2026-07-03) — the command should not
need to reach into other projects to run. The complete engine now lives **right here in this
memory file**. Every time `#share` runs: write a **brand-new, self-contained script** into the
session scratchpad (`/private/tmp/claude-<uid>/.../scratchpad/share_conversation.py` — path from
the "Scratchpad Directory" system context, never a project folder), embedding the template
below verbatim plus that conversation's own `TURNS` data. Run it from scratchpad, then discard
it — nothing is left behind in any project directory.

- **`<format>`**: `html` (default) or `pdf`. **`pdf` is the best share format** — it previews
  inline in WhatsApp / macOS Preview *and* is rendered as **one continuous page** (a small
  injected script sets `@page{size:<w> <h>}` to the full content height) so tables/diagrams
  never get split across a page break. Engine: headless Google Chrome
  (`--headless=new --no-pdf-header-footer --window-size=900,1200 --print-to-pdf`) with
  `*{print-color-adjust:exact}` so backgrounds/colors survive. `--paged` forces standard
  Letter pagination instead (rarely wanted). `html` stays continuous but needs a browser and
  won't preview inline in chat apps.
- **`without <n,…>`**: comma-separated **1-based turn numbers** (each turn = one user prompt
  in order) to drop, together with their replies *and* any diagram/image inside them.
  e.g. `#share html without 6,8`. Guard against out-of-range numbers.
- **`with <n,…>`**: the *opposite* of `without` — comma-separated **1-based turn numbers** to
  **keep**; every other turn is dropped. e.g. `#share pdf with 3,4` shares only turns 3 and 4
  (each with its reply), nothing else. Same out-of-range guard. **Mutually exclusive with
  `without`** — if both are given in one request, ask which was meant rather than guessing.
- **Always save into `~/Downloads`**, filename `<topic-slug>-share[.pdf|.html]` (a short
  slug for *this* conversation's subject, e.g. `banana-pi-router-share`, not a generic
  `conversation-share` — that generic name already collided with a prior export once).
  Announce the path; `without` exports get an `-excl-…` suffix and `with` exports get an
  `-only-…` suffix, so neither overwrites the full copy or each other.

**Engine template** (stdlib only — `argparse, base64, os, subprocess, sys`; adapt `TURNS`,
keep the rest as-is):

```python
#!/usr/bin/env python3
import argparse, base64, os, subprocess, sys

OUT_DIR = os.path.expanduser("~/Downloads")
CHROME  = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
SLUG    = "REPLACE-ME"   # short topic slug for this conversation, e.g. "banana-pi-router"

def U(t): return f"<p>{t}</p>"   # wrap a user turn's text

# ---- fill in from the live conversation: one dict per turn ----
# assistant list items are ("text", html) | ("widget", raw_svg_str) | ("image", base64_png)
def build_turns():
    return [
        {"user": U("..."), "assistant": [("text", "<p>🌟 <strong>Ok [name]</strong> — ...</p>")]},
        # ...
    ]

CSS = """
  :root{--bg:#f6f5f1;--ink:#1a1a18;--muted:#6b6a64;--u:#e8f0fb;--ub:#cfe0f5;--c:#fbfbf9;--cb:#e7e6e0;--accent:#378add}
  *{box-sizing:border-box;-webkit-print-color-adjust:exact;print-color-adjust:exact}
  body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 -apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif}
  .wrap{max-width:900px;margin:0 auto;padding:32px 20px 64px}
  header{text-align:center;margin-bottom:24px}
  header h1{font-size:22px;margin:0 0 4px} header p{color:var(--muted);margin:0;font-size:14px}
  .msg{margin:16px 0;display:flex;flex-direction:column} .msg.user{align-items:flex-end}
  .who{font-size:12px;color:var(--muted);margin:0 6px 4px;font-weight:600}
  .bubble{max-width:94%;padding:12px 18px;border-radius:16px;border:1px solid var(--cb);background:var(--c);box-shadow:0 1px 2px rgba(0,0,0,.04)}
  .user .bubble{background:var(--u);border-color:var(--ub);max-width:88%}
  .bubble p{margin:0 0 10px} .bubble p:last-child{margin:0}
  .bubble h4{margin:16px 0 6px;font-size:15px}
  .bubble code{background:#00000010;padding:1px 5px;border-radius:5px;font-size:.9em}
  .bubble b,.bubble strong{color:var(--accent)} .bubble a{color:var(--accent)}
  ol,ul{margin:6px 0 10px 22px;padding:0} li{margin:4px 0}
  table{border-collapse:collapse;width:100%;margin:8px 0 12px;font-size:12.5px}
  th,td{border:1px solid var(--cb);padding:5px 8px;text-align:left;vertical-align:top} th{background:#0000000a}
  figure.diagram{margin:16px auto;padding:16px;background:#fff;border:1px solid var(--cb);border-radius:14px;box-shadow:0 1px 2px rgba(0,0,0,.04);break-inside:avoid}
  figure.diagram svg{width:100%;height:auto;display:block} figure.diagram img{width:100%;height:auto;display:block;border-radius:8px}
  footer{text-align:center;color:var(--muted);font-size:12px;margin-top:36px}
  @page{margin:14mm}
"""

def render_html(turns, exclude, title):
    parts = []
    for i, turn in enumerate(turns, 1):
        if i in exclude: continue
        parts.append(f'<div class="msg user"><div class="who">You</div><div class="bubble">{turn["user"]}</div></div>')
        for kind, payload in turn["assistant"]:
            if kind == "text":
                parts.append(f'<div class="msg claude"><div class="who">Claude</div><div class="bubble">{payload}</div></div>')
            elif kind == "widget":
                parts.append(f'<figure class="diagram">{payload}</figure>')
            elif kind == "image":
                parts.append(f'<figure class="diagram"><img alt="diagram" src="data:image/png;base64,{payload}" /></figure>')
    note = f'<footer>Faithful export of a Claude Code conversation · personal context removed{(" · excluding turns " + ",".join(map(str, sorted(exclude)))) if exclude else ""}</footer>'
    return ('<!doctype html><html lang="en"><head><meta charset="utf-8">'
            '<meta name="viewport" content="width=device-width, initial-scale=1">'
            f'<title>{title}</title><style>' + CSS + '</style></head><body><div class="wrap">'
            f'<header><h1>{title}</h1></header>' + "".join(parts) + note + '</div></body></html>')

PAGE_SCRIPT = ("<script>function setPage(){var r=document.body.getBoundingClientRect();"
               "var st=document.getElementById('pg')||document.createElement('style');st.id='pg';"
               "st.textContent='@page{size:'+Math.ceil(r.width)+'px '+Math.ceil(r.height)+'px;margin:0}';"
               "document.head.appendChild(st);}setPage();window.addEventListener('load',setPage);</script>")

def to_pdf(html_path, pdf_path, single_page=True):
    src_url = "file://" + html_path
    tmp = None
    if single_page:
        html = open(html_path).read().replace("</body>", PAGE_SCRIPT + "</body>")
        tmp = html_path + ".longtmp.html"
        with open(tmp, "w") as f: f.write(html)
        src_url = "file://" + tmp
    subprocess.run([CHROME, "--headless=new", "--disable-gpu", "--no-pdf-header-footer",
                    "--window-size=900,1200", f"--print-to-pdf={pdf_path}", src_url],
                   check=True, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    if tmp: os.remove(tmp)

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("format", nargs="?", default="html")
    ap.add_argument("--without", default="")
    ap.add_argument("--with", dest="only", default="")   # 'with' is a Python keyword, dest avoids the clash
    ap.add_argument("--paged", action="store_true")
    a = ap.parse_args()
    fmt = a.format.lower()
    if fmt not in ("html", "pdf"): sys.exit("format must be 'html' or 'pdf'")
    drop = {int(x) for x in a.without.replace(" ", "").split(",") if x}
    keep_only = {int(x) for x in a.only.replace(" ", "").split(",") if x}
    if drop and keep_only: sys.exit("use --with or --without, not both")
    turns = build_turns()
    n = len(turns)
    bad = [x for x in (drop or keep_only) if x < 1 or x > n]
    if bad: sys.exit(f"no such turn(s): {bad} (conversation has {n} turns)")
    if keep_only:
        exclude = set(range(1, n + 1)) - keep_only
        suffix = "-only-" + "-".join(map(str, sorted(keep_only)))
    elif drop:
        exclude = drop
        suffix = "-excl-" + "-".join(map(str, sorted(drop)))
    else:
        exclude = set()
        suffix = ""
    html_path = os.path.join(OUT_DIR, f"{SLUG}-share{suffix}.html")
    with open(html_path, "w") as f:
        f.write(render_html(turns, exclude, title=SLUG.replace("-", " ").title()))
    kept = [x for x in range(1, n + 1) if x not in exclude]
    print(f"turns kept: {kept}" + (f"  (dropped {sorted(exclude)})" if exclude else ""))
    if fmt == "html":
        print("wrote", html_path)
    else:
        pdf_path = os.path.join(OUT_DIR, f"{SLUG}-share{suffix}.pdf")
        to_pdf(html_path, pdf_path, single_page=not a.paged)
        print("wrote", pdf_path)

if __name__ == "__main__":
    main()
```

### #backup
Snapshot the whole memory folder. Run the backup script:
`/Users/[name]/.claude/projects/-Users-[name]/memory-backups/backup.sh`
(the script stays in `.claude/`, next to the `memory/` folder it copies).
It keeps the newest 30 snapshots and auto-prunes older ones. Report back the
snapshot path + file count.

**☁️ Snapshots land in `~/Documents/Claude-Memory-Backups/` — a cloud-synced folder, so every
backup is automatically off the machine _(moved there 2026-08-06)_.** They used to sit next to
`memory/` under `.claude/`, which is **not** synced anywhere; `~/Documents` was already covered
by iCloud Drive's *Desktop & Documents Folders* option, so cloud backup needed no new account
or tool. Restore instructions live in `~/Documents/Claude-Memory-Backups/README.md`.
⚠️ **The cloud choice was deliberate — do NOT suggest GitHub for this folder.** A memory folder
accumulates exactly the things that must not be pushed: live API keys and tokens, health
details, home-network layout, and personal context that would sit on the same account other
people browse. Git's versioning is also redundant here — the snapshots already *are* versions.
If a git route is ever wanted, encrypt the archive first.
⚠️ For iCloud specifically, Advanced Data Protection must be ON for these to be
end-to-end encrypted.
_(added 2026-07-03, cloud move added 2026-08-06)_

### #sync [dry-run]
Sync this memory into a **sanitised copy** in a separate folder, for use with another AI tool that must not see everything: **sanitise first, then read every line, then search for leaks, then update the index.** `dry-run` does the checks and reports what would change, writing nothing. This command only **reads** the live memory, and the copy never gets a git remote. _(added 2026-10-07)_

A project memory of its own holds the **manifest** (which files sync and how each is rewritten), the never-sync list, and the keywords for the leak check. The steps:

1. **Diff.** Compare the `sha256` of every manifest source with the saved state, and list files that are in neither the manifest nor the never-sync list. **A new file is excluded until [name] approves it: propose and ask, never include by default.**
2. **Sanitise into a staging folder**, never straight into the target. Each changed file is **rewritten by reading** it, not by a regex pass. Anything with no agreed rule yet (a new section, a new command) stays out.
3. **Read every line** of each changed source and each staged output, and say what was kept, changed or dropped.
4. **Search for leaks** with a script that builds its blacklist from **every** live file, excluded ones included, and searches the whole staging folder, hidden files too. Any unexpected hit stops the run.
5. **Publish and update the index:** snapshot the target, copy the changed files over, regenerate its `MEMORY.md`, save the new state, run the leak search once more on the result.
6. **Report from evidence:** files updated, added, removed and unchanged, new files awaiting approval, and the leak-check counts. Say plainly what could not be checked.

### #cost [last N]
Tell [name] **what this session has cost** — exact, read from the session transcript, not guessed. _(added 2026-10-07: the first answer to "what did this cost?" was a rough estimate, but the transcript holds the real numbers.)_ Do **all four** steps, in this order:

1. **Per-prompt table.** Write the engine below to the scratchpad as `cost.py` and run `python3 cost.py --session <uuid>` (the uuid is the **scratchpad folder name** in the session's system context; omit it to use the newest transcript). `last N` → add `--last N`. Row numbers match `#share`'s turn numbers. Columns: **added to context** (tokens that prompt put into the window = growth since the previous prompt — *the number people usually mean*), **processed uncached** (full-price input incl. cache rewrites), **re-read from cache** (cheap, repeated every API call), **output (thinking)**, **images**, **context at end**, **≈ $ (API rates)** (what the prompt would cost **if billed pay-as-you-go / on Usage credits** — on a **subscription plan** this is a what-if, not a charge; **priced per API call from the model recorded in the transcript for that call** (so a mid-session model switch is handled; the table has a **model** column) using the script's `PRICE` table: input, output, cache read, cache write ×1.25 for 5 min / ×2 for 1 h — **the prices were cached 2026-09-25; check the current price list before relying on them**, and say which model it priced). Thinking tokens are already inside output. A `*` marks calls whose model has no price on file. The script also prints **"By model actually used"** (calls, token buckets, $ per model) and a **what-if line** re-pricing the *same tokens* on Haiku 4.5 / Sonnet 5.5 / Opus 5.5 / Fable 5.1 — always say the what-if assumes identical token counts, which isn't true in practice (thinking effort, tokenizer and fewer/more retries change the count). _(model awareness added 2026-10-07)_ This is **not** how the plan 5-hour/weekly limits are computed — that formula isn't published; say so.
2. **Live plan meter.** Call `mcp__ccd_session_mgmt__get_usage` (`session_id: "self"`; load it with ToolSearch if deferred). Report the 5-hour % and weekly %, reset times, plus the context-window figure and its category split. **This is the only authoritative limit number** — the table is for ranking prompts, not for predicting the %.
3. **Where things ran.** Use the script's "tool calls by where they ran" + programs list. Always state: **every tool call (Bash, Read, Write, Edit, MCP, `ffmpeg`, `python3` …) runs on [name]'s own computer; the *model* — every API call, i.e. the table's "API calls" — runs at Anthropic and only ever sees what comes back as text/images.** Tools that leave the computer (`Artifact`, `WebSearch`, `WebFetch`, the claude.ai docs connector, `mcp-registry`) are listed separately — say "none" when there are none. Caveat to add: programs launched *from inside* a script (e.g. `ffmpeg` called by Python) aren't visible in the transcript, and `--last` doesn't filter this section.
4. **What counts against what** — give this table (adjust only if the session differs):

| thing | fills the **context window** | counts toward **5-hour / weekly limit** |
|---|---|---|
| the prompt text | yes, stays | yes — re-processed every later call (cached = cheap) |
| system prompt, tool list, memory index + hook (~60k at start) | yes, every turn | yes — re-read every call |
| output printed by scripts / tool results | yes, until compaction | yes (and re-read every later call) |
| images I open (frames, sheets) | yes, ~1–3k each, stays | yes, same re-read effect |
| my reply text | yes | yes (output tokens weigh the most) |
| my thinking | mostly not carried forward | yes — billed as output |
| **a script running** (ffmpeg, python, rendering time, CPU) | **no** | **no** — only the text it prints back counts |
| files on disk, the video, clips | **no** | **no** unless I open/print them |
| cache expiry after a long gap | no change | **yes** — whole context re-written once ("processed uncached" spikes) |
| subagents | own window, not this one | yes |

Close with the one-line insight the numbers usually show: **limit cost ≈ number of API calls × context size**, so long tool loops with big contexts (many `Bash`/`Read` rounds, image-heavy) cost far more than the text of the prompt itself; context size is capped (1M here, auto-compact at ~97%) but the limits are cumulative.

**Engine** (stdlib only; reads `~/.claude/projects/-Users-[name]/<uuid>.jsonl`, de-duplicates assistant lines by message id, ignores system-injected "user" lines such as `[Image: …]` notices):

```python
#!/usr/bin/env python3
# #cost engine — per-prompt token cost + where tools ran, from the session transcript (stdlib only)
import argparse, collections, glob, json, os, re

PROJ = os.path.expanduser("~/.claude/projects/-Users-[name]")   # <- your project folder
CLOUD = ("Artifact", "WebSearch", "WebFetch", "RemoteTrigger", "mcp__mcp-registry__")  # data leaves the Mac
UUID_MCP = re.compile(r"^mcp__[0-9a-f]{8}-[0-9a-f]{4}-")                                # claude.ai docs connector

SKIP = {"cd", "echo", "for", "do", "done", "if", "then", "fi", "until", "while", "sleep", "else", "export", "set"}

# $ per 1M tokens: (input, output, cache read). Cache write = 1.25x input (5 min) / 2x input (1 h). Prices as cached 2026-09-25 — re-check if stale.
PRICE = {"claude-fable-5-1": (10, 50, .25), "claude-fable-5": (10, 50, 1), "claude-opus-5-5": (4, 20, .2), "claude-opus-5": (5, 25, .5),
         "claude-opus-4-8": (5, 25, .5), "claude-opus-4-7": (5, 25, .5), "claude-opus-4-6": (5, 25, .5),
         "claude-sonnet-5-5": (2, 10, .2), "claude-sonnet-5": (2, 10, .2), "claude-sonnet-4-6": (3, 15, .3), "claude-haiku-4-5": (1, 5, .1)}

def dollars(model, u):
    p = PRICE.get(model)
    if not p: return None
    cc = u.get("cache_creation") or {}
    w5 = cc.get("ephemeral_5m_input_tokens", u["cache_creation_input_tokens"] - cc.get("ephemeral_1h_input_tokens", 0))
    w1 = cc.get("ephemeral_1h_input_tokens", 0)
    return (u["input_tokens"] * p[0] + w5 * p[0] * 1.25 + w1 * p[0] * 2 + u["cache_read_input_tokens"] * p[2] + u["output_tokens"] * p[1]) / 1e6

def short(c):
    return " + ".join(m.replace("claude-", "") for m, _ in c.most_common()) or "-"

def parts(u):                                   # token buckets of one API call
    cc = u.get("cache_creation") or {}
    w1 = cc.get("ephemeral_1h_input_tokens", 0)
    return dict(inp=u["input_tokens"], w5=cc.get("ephemeral_5m_input_tokens", u["cache_creation_input_tokens"] - w1), w1=w1,
                read=u["cache_read_input_tokens"], out=u["output_tokens"])

def price(model, p):
    r = PRICE.get(model)
    return None if not r else (p["inp"] * r[0] + p["w5"] * r[0] * 1.25 + p["w1"] * r[0] * 2 + p["read"] * r[2] + p["out"] * r[1]) / 1e6

def where(name):
    if name.startswith(CLOUD) or UUID_MCP.match(name): return "cloud"
    if name == "Agent": return "agent"
    return "mac"

def real_prompt(o):
    if o.get("type") != "user": return None
    c = o["message"]["content"]
    if not isinstance(c, str):
        if any(b.get("type") == "tool_result" for b in c): return None
        c = " ".join(b.get("text", "[image]") for b in c)
    return None if c.lstrip().startswith(("[Image:", "[SYSTEM", "<task-notification", "<system-reminder", "Tool loaded", "Base directory for this skill")) else c

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--session", default="")
    ap.add_argument("--last", type=int, default=0)
    a = ap.parse_args()
    f = os.path.join(PROJ, a.session + ".jsonl") if a.session else max(glob.glob(PROJ + "/*.jsonl"), key=os.path.getmtime)
    turns, cur, seen = [], None, set()
    tools, progs, written, inline = collections.Counter(), collections.Counter(), [], [0]
    for l in open(f):
        try: o = json.loads(l)
        except ValueError: continue
        p = real_prompt(o)
        if p is not None:
            cur = dict(text=p.strip().replace("\n", " ")[:60], calls=0, new=0, read=0, out=0, think=0, ctx=0, img=0, usd=0.0, unpriced=set(), models=collections.Counter(), msgs=[], tools=collections.Counter())
            turns.append(cur); continue
        if cur is None: continue
        m = o.get("message") or {}
        if o.get("type") == "user" and isinstance(m.get("content"), list):          # images that entered the context
            for b in m["content"]:
                if b.get("type") == "tool_result" and isinstance(b.get("content"), list):
                    cur["img"] += sum(1 for x in b["content"] if x.get("type") == "image")
        if m.get("role") != "assistant": continue
        for b in m.get("content", []):
            if b.get("type") == "tool_use":
                n, i = b["name"], b.get("input", {})
                tools[(where(n), n)] += 1; cur["tools"][where(n)] += 1
                if n == "Bash":
                    cmd = i.get("command", "")
                    if "<<" in cmd and re.search(r"python3?\b.*<<", cmd): inline[0] += 1
                    for seg in re.split(r"[;&|\n]+", cmd.split("<<")[0]):
                        w = seg.strip().split(" ")[0]
                        if re.fullmatch(r"[A-Za-z][A-Za-z0-9_./-]*", w) and w not in SKIP: progs[w.split("/")[-1]] += 1
                if n == "Write": written.append(os.path.basename(i.get("file_path", "")))
        u, mid = m.get("usage"), m.get("id")
        if u and mid not in seen:
            seen.add(mid)
            cur["models"][m.get("model", "?")] += 1; cur["msgs"].append((m.get("model", ""), u))
            d = dollars(m.get("model", ""), u)
            if d is None: cur["unpriced"].add(m.get("model", "?"))
            else: cur["usd"] += d
            cur["calls"] += 1; cur["new"] += u["input_tokens"] + u["cache_creation_input_tokens"]
            cur["read"] += u["cache_read_input_tokens"]; cur["out"] += u["output_tokens"]
            cur["think"] += (u.get("output_tokens_details") or {}).get("thinking_tokens", 0)
            cur["ctx"] = u["input_tokens"] + u["cache_creation_input_tokens"] + u["cache_read_input_tokens"]
    prev = 0
    for t in turns:                                  # tokens this prompt ADDED to the context window
        t["add"] = t["ctx"] - prev; prev = t["ctx"]
    show = turns[-a.last:] if a.last else turns
    off = len(turns) - len(show)
    print("| # | prompt | model | API calls | added to context | processed uncached | re-read from cache | output (thinking) | images | context at end | ≈ $ (API rates) |")
    print("|--:|---|---|--:|--:|--:|--:|--:|--:|--:|--:|")
    for k, t in enumerate(show, off + 1):
        print(f"| {k} | {t['text']} | {short(t['models'])} | {t['calls']} | {t['add']:,} | {t['new']:,} | {t['read']:,} | {t['out']:,} ({t['think']:,}) | {t['img']} | {t['ctx']:,} | ${t['usd']:,.2f}{'*' if t['unpriced'] else ''} |")
    s = lambda key: sum(t[key] for t in show)
    print(f"| | **total** | | {s('calls')} | {s('add'):,} | {s('new'):,} | {s('read'):,} | {s('out'):,} ({s('think'):,}) | {s('img')} | | **${sum(t['usd'] for t in show):,.2f}** |")
    per = collections.defaultdict(lambda: dict(calls=0, inp=0, w5=0, w1=0, read=0, out=0))
    for t in show:
        for mod, u in t["msgs"]:
            d = per[mod]; d["calls"] += 1
            for k, v in parts(u).items(): d[k] += v
    print("\nBy model actually used:")
    print("| model | API calls | uncached in | cache write | cache read | output | ≈ $ |\n|---|--:|--:|--:|--:|--:|--:|")
    for mod, d in sorted(per.items(), key=lambda x: -x[1]["calls"]):
        c = price(mod, d)
        print(f"| {mod} | {d['calls']} | {d['inp']:,} | {d['w5'] + d['w1']:,} | {d['read']:,} | {d['out']:,} | {'$%.2f' % c if c is not None else 'no price on file'} |")
    tot = {k: sum(d[k] for d in per.values()) for k in ("inp", "w5", "w1", "read", "out")}
    print("\nSame tokens re-priced on other models (what-if — assumes identical token counts; real counts differ with thinking effort and tokenizer): " + ", ".join(f"{m.replace('claude-', '')} ${price(m, tot):,.2f}" for m in ("claude-haiku-4-5", "claude-sonnet-5-5", "claude-opus-5-5", "claude-fable-5-1")))
    un = set().union(*[t["unpriced"] for t in show]) if show else set()
    if un: print("\n* no price on file for: " + ", ".join(sorted(un)) + " — those calls are not in the $ figure.")
    print("\nTool calls by where they ran:")
    for w, label in (("mac", "your Mac"), ("cloud", "leaves the Mac (claude.ai / web)"), ("agent", "subagent")):
        row = {n: c for (g, n), c in tools.items() if g == w}
        if row: print(f"- {label}: " + ", ".join(f"{n} ×{c}" for n, c in sorted(row.items(), key=lambda x: -x[1])))
    print("- programs run by Bash on your Mac: " + ", ".join(f"{n} ×{c}" for n, c in progs.most_common(15)) + f"  (+ {inline[0]} inline python3 scripts)")
    if written: print("- files written (scripts/outputs): " + ", ".join(sorted(set(written))))

if __name__ == "__main__":
    main()
```

⚠️ **Past sessions:** the transcript for an earlier session is `<that session's uuid>.jsonl` in the same folder — pass it with `--session`. Older sessions' files may have been cleaned up.

### #speak on | full | off | last | status
Spoken replies. **Not handled by Claude — two hooks do it**, so it costs no tokens. A `UserPromptSubmit` hook catches `#speak …`, writes the mode to a flag file, and blocks the prompt so it never reaches the model. A `Stop` hook then speaks each finished reply through a **local** text-to-speech model (Kokoro-82M). **`on`** reads the closing summary, or the first ~700 characters when there isn't one; **`full`** reads the whole reply; **`last`** reads the previous reply once. Markdown, code, links, emoji and source lists are stripped first, and a new reply cuts off the one still being read. Hooks load when a session starts, so a new setup needs a new session. The scripts are not in this repo. _(added 2026-10-18)_

### #report
Produce a full memory report:
- **Mandatory per-turn overhead** (paid every turn): `MEMORY.md` index + `working-preferences.md`
  token estimates and their combined total. Note: Claude Code's own system prompt is also
  always loaded but isn't a readable file, so it can't be measured here.
- **On-demand files:** a table of every memory file with its ~token cost (loaded only when read).
- **Totals:** sum across all files + file count.
- **Trim candidates:** largest files flagged for review.
- Token counts are estimates (~chars ÷ 4, roughly ±15%), not an exact tokenizer count.

**⚠️ Rank trim candidates by size × how often the file is read, not size alone _(added 2026-08-06)_.**
Because memory is loaded selectively, splitting a file only pays off when it is *frequently*
opened for questions that don't need all of it. A large file that is read constantly, where
whole sections are dead weight on most questions, is worth splitting. A comparably large file
about a **finished** project is not — it is rarely consulted, so the size never actually costs
anything. Present the read-frequency argument alongside the token count, and don't re-propose
a split that has already been declined.

**Splitting rules, as applied 2026-08-06 (reuse these):** run `#backup` first · move text
**VERBATIM**, never compress — the full log stays intact for debugging, and a compressed
everyday copy can always be kept alongside the full one · leave a pointer block where the
section was, carrying the current-state facts so a passing mention doesn't force opening the
child file · shorten that file's `MEMORY.md` index line (it's paid every turn) and give each
new file its own line · wire reciprocal `[[links]]` · **verify line-by-line against the backup
that nothing was lost** and report the diff.

Related: [[working-preferences]], [[memory-standard]], [[coding-standard]].
