# Decisions

A long project dies of re-arguing settled questions. The board remembers what was decided *and why*, so neither you nor the user has to decide it twice.

## Recording a decision

When the user settles a question about a card, add a journal entry that starts with « Décision : » / « Decision: ». Examples of settling: choosing between variants, rejecting an idea, keeping something as it is, choosing an option in a `decider` card. The entry states the choice and the reason in one sentence:
- « Décision : variante A, le joueur doit pouvoir esquiver. »
- « Décision : écartée, trop proche du jeu X et hors du ton du projet. »

Then set the state:
- **Chosen, to build**: no state, or `encours` if work starts.
- **Chosen, nothing to build** (the question was « keep it or not » and the answer is keep): `fait`.
- **Rejected for good**: set `ecartee: true` on the card, and `etat: "plustard"` so it leaves the active lanes. The card stays, so the reason stays visible. Never delete it unless the user asks.
- **Postponed**: `plustard`, with the condition for coming back if there is one: « Décision : plus tard, après la version anglaise. »

If the decision reflects a lasting rule (« jamais de mini-carte »), also add it to the brief's `refus` or `gouts`.

## Using past decisions

- Before proposing or developing an idea, check for cards with `ecartee: true` and for « Décision » entries on the same subject. Don't propose a rejected idea again unless something has changed. If something has changed, say what: « Tu l'avais écartée pour le coût ; avec le nouvel outil, ce n'est plus le cas. »
- When the user seems to reopen a settled question, remind them of the decision and its reason in one line, then follow their call. They are allowed to change their mind.
- When asked « pourquoi on avait fait ça ? », answer from the journal first.
