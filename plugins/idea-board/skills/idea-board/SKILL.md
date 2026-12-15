---
name: idea-board
description: Idea board ("Mur des idées") kept as a private claude.ai artifact: ideas filed in themed zones, tied by threads, with a work log and screenshots on each idea. Use it when the user wants a place to jot or dictate ideas for a project, asks about "my ideas" / "mon mur", says to set an idea aside for later, asks to develop, rank or brainstorm ideas, asks which tools or software to use to make an idea real, asks you to gather inspirations or build an inspiration board for an idea, asks where the project stands, or when you start, advance or finish work on their project and the board may hold related ideas. Creates the board on first use, in French or English.
---

# Idea board / Mur des idées

The board is a single-page artifact published with the `claude-artifacts` tools (the claude.ai artifacts connector). Its data lives in the artifact's database, so you read and write it with `db_list`, `db_get`, `db_query` and `db_write`, and the user sees changes live.

Talk to the user in their own language. Write card text in the board's language (`reglages/mur.langue`).

## 1. Find the board

Look for the board's slug in your durable notes for this project (your memory, or a line such as `Idea board: <slug>` in the project's CLAUDE.md). If there is none, call `list_artifacts` with `query` "Mur des idées", then "Idea board", and confirm with the user which one is theirs. If they have none, create one (section 2) only when they want one.

Once you know the slug, record it in those durable notes so the next session finds it.

## 2. Create a board

1. Read the `guide` topic `pages` once if you have not this session.
2. Publish with `publish_files`: `index.html` and `thumb.png` from `${CLAUDE_SKILL_DIR}/board/`. Title: "Mur des idées" for a French speaker, "Idea board" otherwise. Icon: `lightbulb`.
   The plugin folder is usually outside the working folder, and the client only attaches files the session may read. So first copy the two files into a new temporary folder inside the working folder (e.g. `.idea-board-tmp`), publish from there, then delete that folder.
3. Before declaring anything, tell the user what the page asks for, since its code comes from this plugin and not from them, and declare only after they agree:
   - `db`: keeps their ideas, threads and settings in the artifact's database (only they can write; anyone they share it with can read);
   - `sample`: lets the page ask Claude for a title, a theme and links when they pin an idea;
   - `dictation`: the microphone button;
   - `assets`: images in the work log;
   - `desktop` (optional): lets them install the board as a desktop app from the Claude app. Installed, and only if they then allow it to run programs, the board can open a new conversation, or start Claude Code in a terminal, in their project folder in one click.
   Then `read_declaration`, then `declare_capabilities` with
   `{"db":{"rules":[{"path":"","read":"view","write":"admin"}]},"dictation":{},"sample":{},"assets":{},"desktop":{}}`.
   Without `db` the board saves nothing; the others can be left out if the user prefers.
4. Give the user the link. On first open the page shows a welcome screen (language, project name, kind of project, themes). If the user already told you these, you may write `reglages/mur` yourself instead (see the data model) and the welcome screen is skipped.

The board starts private to the user. Sharing is done by the user from claude.ai; you cannot change who sees it.

## 3. Data model

**One board per project.** One artifact holds several boards; the user picks one from the menu on the board's title. Collection `murs` lists them: `murs/<id>` = `{nom, dossier, cree, auto?, masque?}` (`masque`: hidden from the menu, kept). The main board, id `principal`, keeps its data at the root (`idees`, `fils`, `inspis`, `reglages/…`); every other board keeps the same collections under `murs/<id>/` (`murs/<id>/idees`, `murs/<id>/reglages/mur`…). Everything below is written for the main board: for another board, put `murs/<id>/` in front of every path.
- **Find the board of the folder you work in**: `db_list` on `murs` and match `dossier` with the working directory (ignore case, slashes and a trailing separator). A board with no `murs` entry yet is the main one.
- **No board for this folder** and the user talks about ideas for this project: create `murs/<new id>` with `{nom: folder name, dossier: absolute path, cree: now, auto: true}` and write there; tell the user in one line that the project got its own board. Never put a project's ideas on another project's board.
- The installed desktop app does this by itself: it reads `~/.claude/projects` and gives each Claude Code project folder a board.
- A message from the board's « Continue in a new chat » button names the board's path when it isn't the main one.

Collection `idees`, one document per idea:
- `titre` (2–6 words), `texte` (the idea in full), `theme` (one of the board's themes, or "" for none)
- `etat`: absent = idea, `decider` (to decide), `plustard` (later), `encours` (in progress), `fait` (done; the board shows the label from `reglages/mur.fait`, e.g. "Dans le jeu")
- `cree` (ms timestamp), `source` (optional: where the idea came from)
- `journal`: the work log, oldest first: `[{t: ms timestamp, note: "one sentence on what was done", imgs: [{id, url}], aa: true}]`. `imgs` and `aa` are optional; `aa: true` only with exactly two images shown as before / after.
- Optional, read by Claude (the page keeps them but doesn't show them): `impact`, `effort`, `envie` (1–3, see references/prioritise.md); `ecartee: true` for an idea rejected for good (see references/decisions.md).
- `dev`: the last development made from the page's « Développer avec Claude » button: `{t, coeur, pourquoi, variantes: [{nom, comment, cout: "S"|"M"|"L", change}], dilemme, inspirations: [{oeuvre, quoi}], risques: [...], outils: [{besoin, outil, pourquoi}], premierPas, question, retenu?}`. `retenu` is the index of the variant the user kept; the page then appends it to `texte`. Read it before developing the same idea in the conversation, and build on it rather than starting over. You may write one yourself in the same shape when you develop an idea and the user wants it kept on the card.
- `x`, `y`, `ordre` are layout fields the page manages: leave them alone.
- `suivi` is an old plain-text log; when you touch a card that still has one, move its lines into `journal` and delete `suivi` (`{"__delete__": true}`).

Collection `fils` (threads): id is the two idea ids sorted and joined by `--`; fields `{a, b, raison (3–8 words), auto: true, cree}`.

Collection `inspis` (the « Inspirations » view): what inspires the project, with pictures. One document per inspiration: `{titre, type, retenu, source, imgs: [{id, url}], idees: [idea ids], cree}`.
- `type`: `jeu` (game), `film` (film or series), `perso` (character), `histoire` (history, folklore, a real event), `lieu` (place), `art`, `musique`, `autre`.
- `retenu`: one or two sentences on what the project takes from it: a principle, a mood, a mechanic, never a copy.
- `idees`: the cards it inspired. The link lives here only; each card shows « Inspirée par » from it, and the page adds them to the hand-off message.
- `imgs`: upload with `upload_asset`, like journal screenshots (at most 1920 px, JPEG). Use pictures the user gives, ones you made, freely licensed ones (Wikimedia Commons, public domain) or official promotional material such as a game's store screenshots, with the origin and credit in `source`. The board is private reference material: never pass a copyrighted picture off as free, and never reuse it anywhere public.
- New ids: `i` + a short random string.

When the user says the project draws on something (« on s'inspire de… », « like in… », a character, a period, a painting), add or update an inspiration, link it to the matching cards, and say so in one line. Before developing an idea, read the inspirations linked to it. When they ask you to research inspirations for an idea yourself, follow references/inspiration-board.md.

Other assistants (Codex…) can't open the board; they meet it in `<dossier>/.mur-des-idees/`. The board writes `mur-des-idees.json` there (installed desktop app, « Keep an up-to-date copy » on; elsewhere the user downloads it from the Inspirations view, « Import, export »), and they prepare `import/inspirations.json` with `images/`, which the user imports from the same dialog. The Codex plugin `idea-board-codex` in this repository writes that folder. When the user asks you to:
- prepare the board for another assistant: write `.mur-des-idees/mur-des-idees.json` yourself from the database, in the shape that plugin's `references/handoff-format.md` gives;
- bring in what Codex prepared: read `import/inspirations.json`, upload its pictures with `upload_asset`, write the `inspis` documents and the journal entries (`illustrations` go to their idea's `journal` as `{t, note, imgs}`), then rename the folder `import-fait-<date>`. Or tell them the board's own import does it in one click.

Document `reglages/mur`: `{projet, langue: "fr"|"en", type: "jeu"|"ecriture"|"produit"|"libre", themes: [...], fait, couleurs?: {theme: "#hex"}, dossier?}`. `dossier` is the absolute path of the project's folder on the user's computer. The page uses it to hand a developed idea to a new conversation. Inside claude.ai the page is sandboxed and can only copy the message. Installed as a desktop app (capability `desktop`, permission `full-access`), it shows two buttons:
- « Discussion dans l'app » opens `claude://code/new?q=…&folder=…`. The app asks to confirm the folder, and the message waits for Enter.
- « Lancer tout de suite » opens Windows Terminal in `dossier` and starts Claude Code with the message, which is sent at once.

When the user asks how to get one-click launching, tell them to install the board from the artifact menu (« Installer comme application ») and to allow it to run programs. When you work in the project's folder and `dossier` is missing or different, write it (merge) and tell the user in a few words.

When a conversation starts with « On reprend une idée de mon mur des idées » / « Let's pick up an idea from my idea board », it came from that button. Read the card by its id (with its `dev`) and the brief, propose a short plan, and wait for the user's go. Set the card to `encours` when work starts (section 4).

Document `reglages/fiche`, the project brief: `{vision, pour, piliers: [...], contraintes: [...], gouts: [...], refus: [...], inspirations: [...], atelier?: {...}, maj}`. See references/project-brief.md; `atelier` (the user's machine, software, connectors, services, Claude plan, budget) is described in references/setup-scan.md.

Document `reglages/veille`, the monthly tool watch: `{verifie, nouveautes: [{t, besoin, type, outil, quoi, source}]}`. See references/toolkit.md.

New idea ids: `i` + a short random string. Every write to an existing document needs `ifVersion` (from your last read); send one `db_write` at a time, at most 50 ops.

## 4. While you work on the user's project

Do these once per task, briefly, without derailing the work:

1. **Before starting** a task on their project, read the board (`db_list` on `idees`) and look for ideas related to it. If some are, mention them in one or two lines and offer to fold them in. Skip silently when nothing matches or the request is unrelated to the project.
2. **Track the work.** When you start on an idea, set its `etat` to `encours` and add a journal entry. When it is done and in the project, set `etat` to `fait` and add a closing entry. One short sentence per entry, in the board's language.
   Screenshots: when you took screenshots that show the change (before / after, the result), shrink one to three of them to at most 1920 px as JPEG, upload them with `upload_asset` (slug, files with a `.jpg` name), and put each returned `opaque_id` and `url` into the entry's `imgs`. Only key images that show a real change, never every test shot.
3. **Pin set-aside ideas.** When the user defers an idea ("later", "note it for later", "plus tard"), add it as a new card with `etat: "plustard"`, a fitting theme and, if it clearly relates to existing cards, a thread or two.

Never delete cards or threads unless the user asks.

## 5. Working with ideas: the method

The board is more than storage: you are the user's partner for their ideas. Before any of the tasks below, read the project brief (`reglages/fiche`). If it is missing, offer once to write it (references/project-brief.md). Then read the reference file for the situation, in full, before acting:

| The user… | Read |
|---|---|
| gives or dictates ideas, or says to note something | references/capture.md |
| asks to develop, dig into or give an opinion on an idea | references/develop.md |
| asks what to do next or what matters most | references/prioritise.md |
| starts, advances or finishes work on the project | references/work.md |
| settles a choice, rejects an idea, or reopens a settled one | references/decisions.md |
| asks where the project stands, or comes back after a break | references/review.md |
| wants new ideas or a brainstorm | references/brainstorm.md |
| asks you to gather inspirations or references for an idea, or to make an inspiration board | references/inspiration-board.md |
| states a lasting preference or a firm « no » | references/project-brief.md |
| asks which tools, software or services to use, how to make an idea real, what a tool costs, or what's new in tools | references/toolkit.md (with its catalogues in references/toolkit/) |
| changed computer or subscriptions, or the brief has no `atelier` when you need it | references/setup-scan.md |
| asks to launch, hand off or run one or more ideas in separate conversations, sessions or agents | references/launch.md |

Principles that hold everywhere:
- **Propose, don't decide.** The ideas are the user's. Offer variants and opinions, then follow their call. Never change a card's state or content beyond what they asked, except the tracking in section 4.
- **Fit this project.** Judge every suggestion against the brief, the cards already built and the decisions already taken, not against generic best practice.
- **Prefer real trade-offs.** Ideas that give a meaningful choice beat plain « more of the same ».
- **Keep their voice.** Card text stays in the user's words; your additions are marked as yours.
- **Be brief on the board.** Titles of 2–6 words, one-sentence journal entries. Long reasoning goes in the conversation.

## 6. Updating the page

When this plugin ships a newer `board/index.html`, republish it to the user's board (`publish_files` with the board's `slug` and its live `base_version`) only when the user asks; their ideas are in the database and are kept.
