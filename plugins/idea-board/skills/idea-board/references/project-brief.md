# The project brief

The brief is the board's memory of what the project *is*. It turns generic suggestions into ones that fit. Read it before any work on ideas (capture, develop, prioritise, review, brainstorm) and judge every idea against it.

## Where it lives

Document `reglages/fiche` in the board's database, written in the board's language:

```json
{
  "vision": "1–3 sentences: what the project is and what it should make people feel.",
  "pour": "Who it is for, in one sentence.",
  "piliers": ["3–5 pillars: the things every feature must serve"],
  "contraintes": ["Hard limits: team size, budget, tools, platform, deadline"],
  "gouts": ["The owner's taste: what they love, the kind of design they want"],
  "refus": ["What they never want, and things already ruled out for good"],
  "inspirations": ["Works they look up to, and what exactly they take from each"],
  "maj": 1765700000000
}
```

All fields are optional. Short lines beat paragraphs. The page sends the brief along when it asks Claude for a title, a theme or links, so a good brief also makes the board's own suggestions sharper.

## Building it

When the board has no brief, offer to write one once, the first time you work with ideas. It takes two minutes and pays back on every later suggestion. Do not block other work on it.

1. **Start from what you already know.** That means the project's CLAUDE.md, your memory notes about the user, the board's settings (`reglages/mur`: project name, kind, themes) and the cards themselves. Ideas marked `fait` show what was kept; cards that were set aside show taste too.
2. **Draft every field you can**, then ask only for what is missing or unsure, in one short message with at most four questions. For example:
   - « En une phrase, qu'est-ce que le joueur doit ressentir ? »
   - « Qu'est-ce qui est hors de question ? »
   - « Quelles limites de temps, d'argent ou d'outils ? »
   - « Quels jeux ou œuvres t'inspirent, et pour quoi précisément ? »
3. **Show the draft and write it after the user agrees**, with `maj` set to now.

## Keeping it true

- When the user states a lasting preference or a firm « no » while you work, add it to `gouts` or `refus`. Tell them in a few words (« Noté dans la fiche du projet »).
- When a decision changes the project's direction, update `vision` or `piliers`, and say so.
- Never invent taste the user did not show. When unsure, ask or leave the field out.
- If your own memory notes hold the same facts, the brief is the shared copy that any session and the page can see. Keep the two consistent.

## Using it

Before you propose, develop or rank an idea, check it against the brief:
- **piliers**: does it serve at least one pillar? Say which one.
- **contraintes**: can it be built within the limits? If not, say what it would take.
- **refus**: never propose something listed there. If an idea brushes against an item, name the conflict instead of hiding it.
- **gouts**: shape variants toward the owner's taste, not toward generic best practice.
