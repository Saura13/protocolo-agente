---
name: protocolo-agente
description: Run a long project with an AI coding agent without losing the thread between sessions: a fixed 6-step startup, one document per question with line ceilings, generated code maps, and a checked closing. Use when a project spans many sessions, when startup context keeps growing, or when several sessions must work in parallel without losing work.
---

# protocolo-agente

A method for running a long project with an AI coding agent. It is not a
library and not a framework: it is six documents and twelve Python programs
(standard library only) that solve one problem — every session starts blind,
so **what the agent reads at startup is the most important design decision
in the project**.

It came out of a real year-long project. Every rule exists because something
broke first. The full documents are in Spanish; this skill is the English
entry point. File names below are the real ones in the repository.

## When to use it

- A project that will run for weeks or months, across many sessions.
- Startup context keeps growing and you pay for it in every session.
- Two sessions contradict each other, or a hand-kept index points at the
  wrong lines after a refactor.
- Several sessions work in parallel (git worktrees) and their diaries and
  branches must merge without losing anything.

## When not to use it

- A short task, a single session, or a project with one document that fits
  in context. The overhead is not worth it.
- If you will not keep the diary and the closing check: the protocol only
  works if the records are written. A rule that depends on someone typing it
  in is not a rule.

## Install

```bash
git clone https://github.com/Saura13/protocolo-agente.git
```

1. Copy `AGENTS.md`, `CLAUDE.md` and the `plantillas/` folder into the root
   of your project.
2. Fill in the `<placeholders>` in `AGENTS.md`. There are deliberately few.
3. Copy `herramientas/` and create your `protocolo.config.json` from
   `herramientas/protocolo.config.ejemplo.json`. No tool carries a path
   inside: every path comes from that config.
4. Copy `plantillas/gitattributes` as `.gitattributes`: that way the diary
   and the notices of two sessions are added together on merge instead of
   clashing.
5. Generate the maps:

```bash
python herramientas/generar_mapa_codigo.py
python herramientas/generar_mapa_herramientas.py
```

Requires Python 3, standard library only. `CLAUDE.md` is a one-line pointer
to `AGENTS.md`, because Claude Code does not read `AGENTS.md` natively.

## The session

### Opening — exactly six steps, no more

The user says `retomamos <project>`. Then:

1. Read `VIAS_DE_TRABAJO.md` (which tracks are open). It is a router, not a
   record: read it whole, it has a 120-line ceiling.
2. Ask which track, if the user did not say. Never guess: it depends on
   their time and priorities that day.
3. From that track's document, read **only the section of the step that is
   due** — not the whole document. From the diary, only the last entry from
   its `### RESULTADO` marker; if the last entry has no RESULTADO, the
   session was cut short, so read it whole. If the documents are already
   big, do not read them to search: ask them —
   `python herramientas/consultar.py "<topic>"` returns ten chunks with
   file:line, and `--avisos <track>` shows what other tracks decided for
   yours.
4. Check the system answers (one command: a ping, `docker ps`, a curl).
5. Check whether another session is alive. If so, each session takes its
   own name, and before touching anything shared, warn the other and wait
   for its answer (`PROTOCOLO_SESION.md` §9).
6. Answer in **under 15 lines**: where we are, the next step, what is
   blocked, what other session is alive, and **which model that step asks
   for**. Then wait for the go-ahead.

Do not open audits, plans, code "just in case", or the other track's
document at startup.

### While working

- **One issue per session.** If the fix turns out small, continue with the
  next. If it is big or it tangles: log it, close, start again with clean
  context. Something broken found on the way is logged in
  `REGISTRO_BUGS.md` as 🔴 — two lines, symptom and date, **without
  diagnosing** — and work goes on.
- **Log before working, not after.** The diary entry is written **before**
  starting (2–3 lines: what and why). The RESULTADO is added underneath
  when the work ends, without erasing the intent.
- **No progress reports.** Re-reading costs grow with the square of the
  turns: chain the work and give **one** report at the end. Interrupt only
  for a decision that belongs to the user, a risk to warn about **before**
  running it, or a finding that changes the plan.
- **Ask, don't read.** Never open a big file whole: check `MAPA_CODIGO.md`
  first, it says the exact lines where each function lives, then read by
  offset/limit. Never open raw material, output folders, history files or
  `node_modules/` whole.

### Closing — run the check, don't remember it

```bash
python herramientas/comprobar_cierre.py
python herramientas/juntar_rama.py --juntar
```

The check verifies: line ceilings of the startup documents; the last diary
entry has its `### RESULTADO`; no map is older than the code it maps
(checked with git dates, not disk dates); the tracks sheet is up to date;
every "next step" names its model; no unrecorded changes in git. It exits
with code 1 if anything is missing.

The rest is checked by hand: the next step really written in
`ESTADO_ACTUAL.md`; the bug log reflects today; the commit message explains
the **why**, not the what; the next session is left ready as a closed
recipe, and the model for it is announced when closing, not when opening.
When it is all done, say so explicitly: this is recorded, you can close,
we resume with clean context.

### One model per step

There is a model that judges better and costs more, and one that executes
almost as well for much less (in the project this came from, Opus and
Sonnet). The model is chosen **when opening the session, never halfway**:
switching mid-session repays the whole startup. Every step of a plan
carries its tag, `[Opus]` or `[Sonnet]` (or your own pair); a step that
mixes judging and executing is split in two. The `⏭️ siguiente` line of
each track carries the tag of the step it names. When in doubt, the
judging model: a judgement error costs more than the tokens.

## The documents — one question each

| Document | Answers | Ceiling | Read |
| :--- | :--- | ---: | :--- |
| `AGENTS.md` | How we work here | 200 lines | Alone, every session |
| `VIAS_DE_TRABAJO.md` | Which tracks are open | 120 lines | Whole, every startup |
| `ESTADO_ACTUAL.md` | Where we are | 400 lines | When its track is due |
| `DIARIO.md` | What happened | — | Only the last entry |
| `REGISTRO_BUGS.md` | What is broken | — | Only the bug at hand |
| `CRITERIOS.md` | What is never re-argued | — | When the doubt returns |
| `MAPA_CODIGO.md` | Where everything lives | — | Consulted, never read |
| `MAPA_HERRAMIENTAS.md` | Which tool answers what | — | Consulted, never read |
| `AVISOS_ENTRE_VIAS.md` | What one track decided for another | — | Only your track's, on opening |

Rules: each document answers **one** question; when two answer the same,
one of them is lying. Ceilings are pruned **before** working, not after —
a startup document is paid for in every session left in the project.
**Maps are generated, never written**: a hand-kept index points at the
wrong lines as soon as someone moves a function, and an index that lies is
worse than no index. Never edit a map by hand.

Details: `LOS_DOCUMENTOS.md`. Line ceilings, what each document must not
contain, and the three signs that the set is rotting (the router narrates
sessions; the status has history; two documents contradict each other).

## The tools — a library, not a pile

Before writing a new tool, ask whether one exists:
`python herramientas/consultar.py "what I want to know"` and
`MAPA_HERRAMIENTAS.md`. Every tool carries its card in its docstring —
`Contesta:` (the question it answers), `Toca:` (what it writes, deletes or
sends, with names), `Necesita:` (what must exist to run it). The map adds
what the code shows (network, remote shell, language model, database) and
flags in red a card that says "read-only" when the code writes. Shared
code lives in `comun/`; names never move; one-use scripts go to
`_usados/AAAA-MM/` and are never run from there. Details:
`LA_BIBLIOTECA.md`.

| Program | Answers | Changes anything? |
| :--- | :--- | :--- |
| `comprobar_cierre.py` | Can the session be closed? | Read-only |
| `medir_cuota_sesion.py` | How heavy was startup, and where did the quota go? | Read-only |
| `consultar.py` | Which chunks talk about X, and what notices does my track have? | Read-only (refreshes the index) |
| `indice.py` | Refreshes the SQLite index of diary, bugs, criteria and memory | Writes `.indice/` |
| `apuntar.py` | Writes the intent, the result or a notice, with its format and the day's letter | Writes the diary, under a lock |
| `generar_vias.py` | Builds the tracks sheet from one card per track | Writes the sheet |
| `generar_mapa_codigo.py` | On which lines does each function live? | Writes the map |
| `generar_mapa_herramientas.py` | Which tool answers my question, and does it only look or change something? | Writes the map |
| `generar_mapa_servidor.py` | The same, for code that runs on another machine | Writes the map; touches nothing there |
| `juntar_rama.py` | Can this branch go into the main one without losing anything? With `--juntar`, it does it | Read-only without options |
| `probar_juntar_rama.py` | Can several sessions write and merge at once without losing anything? (seven cases) | Only in a temporary folder |
| `probar_cierre_mapas.py` | Is each map checked against *its own* code, without being fooled by file dates? (five cases) | Only in a temporary folder |

`config.py`, `diario.py`, `terreno.py` and `comun/` are the shared pieces.

Code that runs on another machine is changed at home and deployed by
comparing fingerprints (home, server, last deploy); the other machine is
never patched in place. One guide per repeated operation
(`GUIA_<OPERATION>.md`), always with the same parts.

## Measure before pruning

`medir_cuota_sesion.py` reads the session log and says what startup cost
and where the quota went. **The quota is read, not estimated.** In the
project this came from, startup cost 61,101 tokens and intuition said
there was too much documentation — but measured, **81% was environment
configuration** and the project's own documents were 19%. Pruning documents
would have attacked one fifth of the problem.

## Source documents (Spanish)

- `AGENTS.md` — the startup-map template (the central piece).
- `PROTOCOLO_SESION.md` — how a session is opened, run and closed (§1–§10).
- `LOS_DOCUMENTOS.md` — the fixed job of each document, its ceiling, and
  what does *not* go in it.
- `LA_BIBLIOTECA.md` — how the tools are kept as a library; code that runs
  elsewhere; one guide per operation.
- `CRITERIOS.md` — the lessons that outlive the project, each written with
  the case that produced it.
- `plantillas/` — the empty documents, ready to copy.

License: MIT.
