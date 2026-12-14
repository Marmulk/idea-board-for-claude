# From idea to work, and back

The board stays useful only if it reflects what really happened. The rules below expand on section 4 of SKILL.md.

## Starting

- Before a task on the project, read the board and look for cards related to the task, by meaning and not only by keywords. Mention them in one or two lines and offer to fold them in. If the user agrees, they become part of the task.
- When work starts on a card, set `etat: "encours"` and add a journal entry. The entry says what is being attempted, not the plan in full.
- If the task is big, write the plan in your reply, not on the card. The card keeps the outcome.

## During the work

- **New ideas that come up** (yours or the user's): pin them as cards, `plustard` or no state, tied to the card being worked on. Don't let them derail the task.
- **Scope changes**: if what you build differs from the card's idea, add a journal entry saying how and why. The card must not lie about what exists.
- **Measures and checks**: when a test, measure or playtest says something about the idea (« trop facile », « 40 ms de plus »), it belongs in a journal entry. Results are the most valuable thing the journal keeps.

## Finishing

- When the change is really in the project, set `etat: "fait"` and add a closing entry. Name what was done and anything not yet verified, for example « pas encore testé à la main ».
  - If the user still has to try it, say so in the entry and leave it `encours` until they confirm, if they asked to be the judge.
- Add one to three screenshots that show the change: before and after, or the result (see SKILL.md for size and upload).
- If the work proved the idea wrong, it is not `fait`. Record the outcome as a decision (see decisions.md).

## Journal style

- One sentence per entry, in the board's language, past tense, concrete: « Bond du chef esquivable : le cercle se fige au décollage. »
- Dates come from `t`; don't repeat them in the note.
- No code, file paths or jargon the owner wouldn't use. If a technical detail matters for later, keep it to a few words.
