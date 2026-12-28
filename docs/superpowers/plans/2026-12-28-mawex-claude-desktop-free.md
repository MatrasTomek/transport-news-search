# Mawex in Claude Desktop (free plan) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A self-contained directory `desktop/mawex/` holding everything needed to run Mawex topic research and Facebook post writing in a Claude Desktop project on a free account.

**Architecture:** One merged prompt (pasted into the project instruction) derived from `.claude/commands/tematy.md` and `.claude/commands/post.md`, with Claude Code specifics replaced by what the Desktop app offers. The Mawex profile and sources are copied next to it as project knowledge files. A README explains setup and use.

**Tech Stack:** Markdown only. Checks use `grep`, `diff`, `git status`.

**Spec:** `docs/superpowers/specs/2026-12-28-mawex-claude-desktop-free-design.md`

## Global Constraints

- Create files only in `desktop/mawex/`. Do not modify `.claude/commands/`, `agensi/`, `firmy/`, or the root `README.md`.
- All four files in `desktop/mawex/` are in Polish, in the register of the existing commands.
- Facebook only. No company switching, no blog articles, no images.
- Quality rules of `tematy.md` ("Zasady jakości") and the post rules of `post.md` (Krok 5) carry over with unchanged meaning.
- The prompt names no Claude Code tool or syntax: no `Glob`, `Write`, `Read`, `WebFetch`, `WebSearch`, `Bash`, `$ARGUMENTS`, `` !`date ``, `node -e`, `firmy/aktywna.md`, no frontmatter. It says what to do ("wyszukaj w sieci", "otwórz stronę", "policz narzędziem do uruchamiania kodu").
- Do not commit. The owner commits himself.

## Review Focus

Each line is pinned by a check in Task 1, Step 4.

- Message that is neither `tematy` nor `post` (a follow-up such as "skróć do 500 znaków", or an ordinary question): the prompt must treat it as a correction of the last post or a normal conversation, not as an error.
- `post <nr>` with no report in the conversation and none in project knowledge: asks the owner to paste or attach a report, writes nothing.
- `tematy 14:` with an empty list after the colon, or more than 8 topics: default areas for the first; first 8 kept with a note for the second.
- Several reports in project knowledge: the newest by the date in the title line `# Tematy na blog — RRRR-MM-DD` is used, and the post output names which report it used.
- File creation switched off: no exact count is possible; the post is still delivered with the note „Nie udało się policzyć znaków — długość szacunkowa.”

---

### Task 1: Project instruction and knowledge files

**Files:**
- Create: `desktop/mawex/instrukcja-projektu.md`
- Create: `desktop/mawex/profil.md` (copy of `firmy/mawex/profil.md`)
- Create: `desktop/mawex/zrodla.md` (copy of `firmy/mawex/zrodla.md`)

**Interfaces:**
- Consumes: `.claude/commands/tematy.md`, `.claude/commands/post.md`, `.claude/commands/content.md` (scope parsing rules only).
- Produces: the chat commands `tematy [dni][: temat1, temat2…]` and `post [<nr>] [ekspercki|lekki] [limit] [wskazówki]`; knowledge file names `profil.md` and `zrodla.md`, which the prompt refers to by exactly these names. Task 2 documents these.

- [ ] **Step 1: Copy the knowledge files**

Run: `mkdir -p desktop/mawex && cp firmy/mawex/profil.md firmy/mawex/zrodla.md desktop/mawex/`

In `desktop/mawex/profil.md` only, replace the HTML comment on line 2 with `<!-- Kopia dla projektu „Mawex” w Claude Desktop. Wgraj ten plik do wiedzy projektu. Oryginał dla wersji CLI: firmy/mawex/profil.md. -->`. Change nothing else.

- [ ] **Step 2: Write `desktop/mawex/instrukcja-projektu.md`**

The whole file is the text to paste: no frontmatter, no explanation for a human reader. Sections in this order:

1. **Rola i pliki.** You work for the company described in `profil.md` (project knowledge); `zrodla.md` lists trusted sources. If `profil.md` is not available, say „Brak pliku profil.md w wiedzy projektu — wgraj go.” and stop.
2. **Rozpoznanie polecenia.** First word `tematy` → section 3. First word `post` → section 4. Anything else → if a post was written earlier in the conversation, treat it as a correction of that post (section 4, re-count rule); otherwise answer normally and add the usage block:
   ```
   tematy [dni]                  — nowości w obszarach domyślnych
   tematy [dni]: KSeF, e-CMR     — nowości tylko w podanych tematach
   post <nr> [ekspercki|lekki] [limit znaków] [wskazówki]
   ```
3. **`tematy`.** Carry over Kroki 1–6 of `tematy.md` with these changes:
   - Arguments: text before the first `:` is the days argument (same rule: 1–365, >365 → 365 with note, anything else → 14 with note when non-empty). Text after `:` is the scope, parsed by rule C of `content.md` (split on commas and semicolons, trim, drop empties and case-insensitive duplicates, keep order, max 8 with the note „Użyto pierwszych 8 tematów.”). Empty scope → areas from „Obszary domyślne” in `profil.md`.
   - Date: use today's date known to you; write it in the report header. If you do not know it, ask before searching.
   - Search budget: at most 3 searches per area; open a page only for a result that may become a topic.
   - Output: the report as one Markdown document (a file to download when file creation is available, otherwise in the reply), named `RRRR-MM-DD.md`, in the exact format of Krok 6 of `tematy.md`. Then the list of titles with urgency and the line „Zapisz raport w firmy/mawex/raporty/, a jeśli chcesz pisać posty w innej rozmowie, dodaj go do wiedzy projektu.”
4. **`post`.** Carry over Kroki 1–5 and 8 of `post.md` with these changes:
   - Report choice, in order: the report produced or attached in this conversation; the newest report in project knowledge by the date in its title line; otherwise say „Nie mam raportu. Uruchom »tematy« albo wklej lub załącz raport.” and stop.
   - Counting: when the code tool is available, count the post's characters with it as Unicode code points after trimming (emoji count as one); shorten at most twice, same warning text as `post.md`. Without the tool: estimate and add „Nie udało się policzyć znaków — długość szacunkowa.”
   - Output: „Firma: <nazwa>”, „Raport: <tytuł raportu>”, the post between `─────` lines, `Znaków: N / limit`, notes, the hint line from Krok 8. No file is saved.
5. **Zasady jakości.** The "Zasady jakości (obowiązkowe)" list from `tematy.md`, stated once and applying to both commands.

- [ ] **Step 3: Check that no Claude Code specifics remain**

Run: `grep -nE 'Glob|WebFetch|WebSearch|\bWrite\b|\bRead\b|Bash|\$ARGUMENTS|!`date|node -e|aktywna\.md|^---$|allowed-tools' desktop/mawex/instrukcja-projektu.md`
Expected: only `---` lines that are part of the report format block; nothing else.

- [ ] **Step 4: Check rule coverage and the Review Focus cases**

Run each; every one must print at least one line:
```bash
f=desktop/mawex/instrukcja-projektu.md
grep -n '365' $f && grep -n 'domyślne 14 dni' $f
grep -n 'pierwszych 8' $f
grep -n 'Obszary bez istotnych nowości' $f && grep -n 'Do obserwacji' $f
grep -n '🔴' $f && grep -n 'uchwalone' $f
grep -n 'Nie mam raportu' $f
grep -n 'Tematy na blog — RRRR-MM-DD' $f
grep -n 'długość szacunkowa' $f
grep -n 'Limit przycięto' $f && grep -n '3000' $f
grep -n 'Zachęta w poście' $f && grep -n 'Bez formatowania Markdown' $f
grep -n 'Brak pliku profil.md' $f
```
Then read the file once against `tematy.md` and `post.md` side by side and confirm: every status value, every urgency rule, every post rule of Krok 5 and the report format are present with unchanged meaning; section 2 handles a message that is neither command.

- [ ] **Step 5: Check the copies**

Run: `diff firmy/mawex/zrodla.md desktop/mawex/zrodla.md && diff <(sed 2d firmy/mawex/profil.md) <(sed 2d desktop/mawex/profil.md) && echo OK`
Expected: `OK`

### Task 2: README for the owner

**Files:**
- Create: `desktop/mawex/README.md`

**Interfaces:**
- Consumes: command forms and file names from Task 1.

- [ ] **Step 1: Write `desktop/mawex/README.md`**

Sections, in order, short:

1. **Co to jest** — two sentences: Desktop version for Mawex on a free account; the CLI version in `.claude/commands/` is separate and unchanged.
2. **Ustawienie (raz)** — numbered: create project „Mawex”; paste the whole of `instrukcja-projektu.md` into the project instruction; upload `profil.md` and `zrodla.md` to project knowledge; switch on file creation in Settings → Capabilities (needed for exact character count); make sure web search is on. Add: if the instruction field rejects the text as too long, upload `instrukcja-projektu.md` to project knowledge instead and put in the instruction: „Postępuj zgodnie z plikiem instrukcja-projektu.md z wiedzy projektu.”
3. **Użycie** — the three command forms with one example each, and the follow-up phrases.
4. **Raport w innej rozmowie** — download the report; save it in `firmy/mawex/raporty/`; to write posts in a new conversation, add it to project knowledge or attach it to the message.
5. **Zmiana profilu albo źródeł** — edit the copy here and upload it again; the copy in `firmy/mawex/` is separate and has to be changed by hand if the CLI should follow.
6. **Pierwsze uruchomienie — lista prób** — the five checks from the spec's Verification section, in Polish, with a line asking to report which one failed and whether the free limit ran out during `tematy 14`.
7. **Uwaga** — the "materiał roboczy" sentence from the root README.

- [ ] **Step 2: Check README against Task 1**

Run: `grep -n 'instrukcja-projektu.md\|profil.md\|zrodla.md' desktop/mawex/README.md && ls desktop/mawex`
Expected: all three names appear; `ls` prints exactly `README.md instrukcja-projektu.md profil.md zrodla.md`.

- [ ] **Step 3: Check nothing existing changed**

Run: `git status --short`
Expected: only untracked `desktop/`, the two new files under `docs/superpowers/`, and the pre-existing untracked `Zmiany podatkowe 2027.pdf`. No ` M` lines.
