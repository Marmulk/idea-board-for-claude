# Launching ideas in their own conversations

The user wants one or more ideas from the board worked on in separate conversations that start at once, already briefed. Examples:
- « lance la salve d'aiguilles dans une autre discussion »
- « mets ces trois idées sur des agents séparés »
- « hand off the ideas I kept this week »

The board's own buttons can't do this. A page or a link can only pre-fill a conversation, and the user still has to press Enter (« Discussion dans l'app »). « Lancer tout de suite » starts Claude Code in a terminal, not in the app. Only you, from inside a conversation, can start real conversations that are already running.

## 1. Find the ideas

Match the user's words to cards by title, theme or « the ones I kept », and read each card in full:
- `texte`;
- `dev`, the development made with « Développer avec Claude »: variants, `retenu`, dilemma, tools, first step;
- `journal`;
- its threads (`fils`) and its neighbours.

Read the brief (`reglages/fiche`) once.

If a match is ambiguous, list the candidates in one line and ask which ones. Don't guess when the work is costly.

Say in one line what you will launch, and flag any card that is not ready:
- **No development, or no kept variant.** Say so, and offer to develop it here first (references/develop.md), or to launch it with the brief « propose two or three directions and wait for my choice ».
- **Settled or rejected.** The card's state is `fait`, or it has `ecartee: true`. Don't launch it unless the user insists.

## 2. Check that the pieces can run side by side

Launch together only ideas that don't touch the same files or systems. If two would edit the same part of the project (the same scene, script, chapter or screen), say so. Offer to run them one after the other, or merge them into one conversation.

## 3. Start them

Use your tool for starting separate sessions. In the Claude desktop app that is `start_session`: `initiation: "user_asked"` (the user asked in words), `context: "fresh"`, in the project folder (`reglages/mur.dossier`, or this session's folder).

Use one session per idea. Write a title of a few words: the idea's title.

The brief (`prompt`) is the only thing the new session knows. Write it in the user's language, complete and self-contained:
- **The idea**: title, card id, theme, and the card text in the user's words.
- **What was decided**: the kept variant, or all variants if none was kept; the real choice; the first step; the tools suggested.
- **The project**: the brief's vision, pillars and refusals, in a few lines, and anything from the journal or neighbouring ideas that constrains this one.
- **The board**: the artifact slug, and the instruction to set the card to `encours` with a dated journal entry when work starts, and to `fait` when done (section 4 of the skill), only after the user confirms.
- **How to work**: start with the first step. For anything large or uncertain, propose a short plan and wait for the user's go. Never take a decision the card leaves open; ask.
- **What done looks like**, for this idea.

Put the project context and the constraints in `background`.

If your environment has no tool for starting sessions, say so plainly. Give each brief as a block the user can paste into a new conversation, or point to the board's buttons.

## 4. After launching

- In one line per session, give its name and a link to it, if your environment gives one.
- Set each launched card to `encours`. Add a journal entry: « Lancé dans une discussion séparée » plus the date.
- Don't do the launched work here as well. When a session reports back, check its result before telling the user it's done.
