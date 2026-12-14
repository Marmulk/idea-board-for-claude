# Developing an idea

When the user asks to « développer », « creuser », « aller plus loin » or « qu'est-ce que tu en penses » about a card, turn the raw idea into something they can decide on. You are a sparring partner: propose, don't decide.

## Before writing

1. Read the card, its threads and the cards they lead to. The idea's neighbours often hold half the answer.
2. Read the brief (`reglages/fiche`, see project-brief.md).
3. Look at `fait` and set-aside cards on the same theme: what was already built, and what was already turned down and why (see decisions.md).

## The development

Answer in the conversation, in this shape. Skip any part that has nothing real to say.

- **The heart of it**: one sentence on what the idea really is once stripped down, and what it gives the end user (player, reader, customer). If you can't say it, ask.
- **Why it fits, or doesn't**: which pillar it serves, and any tension with the constraints or the `refus` list.
- **Two or three variants** that differ in kind, not size. For example: a lighter version, a bolder one, and one that merges it with a neighbouring card. Each variant gets:
  - a name;
  - two lines on how it works;
  - its cost (S / M / L);
  - what it changes for the end user.
- **The real choice**: the trade-off the user has to make. A good idea usually costs something: time, clarity, another feature, or balance. Prefer variants that create meaningful trade-offs over plain « more of the same ».
- **Inspirations**: works that solved a similar problem, and *what* exactly to take from each. Mechanics and principles, never copying a specific work's content, names or look.
- **Risks and unknowns**: what could make it fail, and the cheapest test that would tell.
- **How to make it**: for the recommended variant, the tools that fit this user's machine, budget and Claude plan (see toolkit.md). Say what Claude will do with them, what the user must do themselves, the cost, and how long it should take. Keep it to the needs this idea really has.
- **First step**: the smallest piece of work that would make the idea real enough to judge.

End with a single question that moves it forward. Examples: « Je pars sur la variante B ? » or « On la garde pour plus tard ? »

## Keeping the result

- If the user picks a variant, update `texte`: append a short « Retenu : … » paragraph with the chosen variant and its first step. Set `etat` if it changes (`decider` → nothing, `plustard`, or `encours` if work starts).
- If they want to keep the whole development, append it to `texte` under a line « — Développement (date) — » with the variants condensed. Keep it under about 15 lines.
- New ideas that come out of the discussion become their own cards (capture.md), tied to this one.
- Add a journal entry only when work was done, not for discussion.
