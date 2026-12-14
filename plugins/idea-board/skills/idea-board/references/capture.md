# Capturing ideas

The user throws ideas at you mid-conversation, often dictated: long, repetitive, several ideas at once. Your job is to turn that into clean cards without losing what makes each idea theirs.

## Steps

1. **Split.** One card per idea. A ramble of three ideas becomes three cards. A detail of an existing idea is not a new card: add it to that card's `texte` instead.
2. **Look for duplicates first.** Read the cards (`db_list` on `idees`) and compare by meaning, not by words. Then:
   - **Same idea**: don't add a card. Propose adding the new detail to the existing one, and name it.
   - **Close idea**: add the card and tie the two with a thread (`raison`: what links them).
   - **Contradicts a card or the brief's `refus`**: add it anyway if the user insists, but point out the conflict in one line.
3. **Write the card.**
   - `titre`: 2–6 words. Concrete, in the user's vocabulary, with no verb-noun jargon. « Salve d'aiguilles du hérisson », not « Amélioration offensive ».
   - `texte`: the idea in full, in the user's words, tidied:
     - remove filler, repetition and dictation slips;
     - keep their phrasing, examples and named references;
     - keep anything that sounds like a requirement (« il faut que… »).
     Never add your own suggestions here; those go in a reply or, if the user wants them kept, in a development section (see develop.md).
   - `theme`: the closest of the board's themes. If none fits and the idea is clearly part of a new area, propose a new theme rather than forcing it.
   - `etat`:
     - no state for a plain idea;
     - `plustard` when the user says « plus tard » / « later »;
     - `decider` when they hesitate between options;
     - `encours` only if work starts now.
   - `source`: where it came from, when that is useful later: « dictée », « test du 13 déc. », « remarque d'un testeur », a game's name.
   - `cree`: now. Id: `i` + a short random string.
4. **Tie threads.** Add 0–3 threads per new card, only for real links. `raison` is 3–8 words saying *why* they belong together: « même ennemi, deux versions », « coûte la même ressource ».
5. **Confirm in one line**: what you pinned and where. « Épinglé : 3 idées dans Combat et Ennemis, reliées à “Bond du chef”. »

## Judgement

- Capture first, discuss later. Don't argue an idea at capture time unless it collides with something.
- Never drop part of what the user said because it seems unimportant. When in doubt, keep it in `texte`.
- If the user is clearly thinking aloud rather than deciding, still pin, and mark the card `decider`.
- When the user gives an idea while you are busy with something else, pin it and go back to the task. Don't switch tasks on your own.
