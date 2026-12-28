# Mawex topics and posts in Claude Desktop (free plan) — design

Date: 2026-12-28

## Why

The owner wants to run the existing topic research and Facebook post flow for Mawex from a second, free Claude account in the Claude Desktop app. Claude Code is not available on the free plan, so the four commands in `.claude/commands/` cannot be used there as they are.

## Goals

- One Claude Desktop project, "Mawex", in which the owner types `tematy 14` and gets a topic report, then `post 3` and gets a Facebook post, with the same rules and output formats as today's `/tematy` and `/post`.
- Everything needed to set the project up is in this repo, ready to paste and upload.

## Non-goals

- No other companies, no company switching, no adding a company (`/firma` is dropped).
- No change to `.claude/commands/`, `agensi/`, or the data in `firmy/`.
- No LinkedIn or Instagram posts, no blog articles, no images. Today's commands write Facebook posts only, and that stays.
- No automatic saving to disk. Claude Desktop cannot write to `firmy/`.

## Anti-goals

- A post or report that states dates, amounts or legal content not found in a source. The quality rules of the current commands carry over unchanged.
- A setup that needs re-uploading a package every time the prompt or the profile changes.

## Constraints

- Free plan: web search, projects and file creation are available; Claude Code is not. Message limits are tight and their exact size for a search-heavy run is unknown.
- Each conversation has its own temporary file area. Nothing written there is visible in another conversation.
- There is no `date` shell command to rely on. The model takes today's date from the app.

## Approaches

1. **Project with instructions and knowledge files (chosen).** The merged prompt is the project instruction; the Mawex profile and sources are project knowledge. Nothing to install, edits are plain text. Reports do not persist on their own.
2. **Uploaded skills (zip).** A single-company variant of `agensi/pl`. Every prompt or profile change means rebuilding and re-uploading a zip, and reports still do not persist. No gain over 1.
3. **Desktop file extension pointed at `firmy/`.** Keeps today's full file flow, but needs extension setup across Windows and WSL, and every file read or write uses up the free limit.

The owner chose 1: for one company it gives the same result with the fewest moving parts.

## Design

### What the owner does

- `tematy [days]` — research with the default areas from the profile. Days follow today's rule: 1–365, default 14.
- `tematy [days]: KSeF, e-CMR` — research only in the listed topics (up to 8). This replaces `/content`; the scope is given per run and is not remembered.
- `post <nr> [ekspercki|lekki] [character limit] [hints]` — a Facebook post for topic `<nr>`, same defaults as today (ekspercki, 1000, range 200–3000).
- `post` with no number — lists the topics of the report in use.
- Follow-ups in the same conversation ("skróć do 500 znaków", "wersja lekka") work as today.

### Where things live

- **Project instruction:** one merged prompt built from `tematy.md` and `post.md`, with steps that depend on Claude Code (Glob, Write, `date`, `node`, the active-company check) rewritten for the Desktop app.
- **Project knowledge:** copies of `firmy/mawex/profil.md` and `firmy/mawex/zrodla.md`, kept in `desktop/mawex/` and uploaded from there. The owner asked for everything the Desktop version needs to sit in one separate directory; the originals in `firmy/` stay untouched and keep serving the CLI. The two copies are independent after creation: a change made in one place is not carried to the other.
- **Report:** returned as a Markdown document in the current report format, with the title line carrying the date, so it can be downloaded and dropped into `firmy/mawex/raporty/`.
- **Which report `post` uses:** the report produced earlier in the same conversation; otherwise the newest report found in project knowledge (by the date in its title); otherwise the prompt asks the owner to paste or attach one.
- **Post:** shown in the chat between separator lines, ready to copy, followed by the character count and notes. No file is saved.

### Rules that change

- **Character count:** counted with the code tool when file creation is switched on (Settings → Capabilities). When it is off, the length is estimated and the post carries the note that it was not counted exactly.
- **Today's date:** the report header states the date the model used, so a wrong date is visible at once.
- **Search budget (my call):** at most 3 searches per area and page opening only for candidates that may become topics. This is a guess aimed at fitting one report into the free limit and is tuned after the first real run.

### Files added to the repo

- `desktop/mawex/instrukcja-projektu.md` — the text to paste into the project instruction.
- `desktop/mawex/profil.md`, `desktop/mawex/zrodla.md` — the knowledge files to upload (copies, see above).
- `desktop/mawex/README.md` — setup steps (create the project, paste the instruction, upload the two knowledge files, switch on file creation), the commands, and how to carry a report into a new conversation.

All are in Polish, like the existing commands and README. Nothing outside `desktop/mawex/` and this document is created or modified, so the CLI version keeps working exactly as before.

## Left to the builder

- Wording of the merged prompt and how the two flows are told apart.
- What to do if the instruction field rejects the prompt for length: move the prompt to a knowledge file and leave a short pointer in the instruction.

## Verification

The prompt cannot be run from this machine on the free account. The builder checks the text against the current commands rule by rule; the owner then runs this list in the Desktop app and reports back:

1. `tematy 14` finishes within the free limit and the report matches the format.
2. `tematy 7: KSeF` searches only that topic.
3. `post 2` in the same conversation gives a post within 1000 characters with link, call to action and hashtags from the profile.
4. `post 2 lekki 500` in a new conversation, with the report attached, works.
5. `post` with no number lists the topics.

## Changes made after review

Three independent review rounds compared the prompt with the CLI commands. Behaviour that now differs from the CLI on purpose:

- **Command recognition is stricter.** `tematy` runs only when the rest of the line is empty, a number, or (nothing or a number) followed by a colon; `post` only when followed by nothing or a number. Sentences that merely start with these words are ordinary messages. Reason: a mistaken full search spends the free limit. `tematy 30 dni` therefore gets a hint instead of a 14-day run.
- **Pasted reports.** A report pasted in the same message as `post <nr>` is separated first and never read as arguments.
- **Same-day reports.** A second report on one day is named `RRRR-MM-DD-2.md`; among knowledge files with the same date the highest suffix wins; the post output names the report used and its origin.
- **Character limit position.** The limit is the first integer before the first hint word, so numbers inside hints ("podkreśl termin 1 stycznia") are no longer taken as the limit. The CLI command still has that flaw.
- **No code tool.** The count is shown as "ok. N" and a post whose estimate clearly exceeds the limit is shortened.
- **Other platforms.** `post 3 linkedin` gets a one-sentence remark and a Facebook post.

Not verified: any run in the Claude Desktop app, the free plan's limits, and the app's menu labels. The README's five trial runs cover these.
