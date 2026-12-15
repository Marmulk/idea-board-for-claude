---
name: illustrate-ideas
description: Draw the ideas on the user's Idea board (« Mur des idées ») with image generation, from the board's exported file, and hand the pictures back for import onto the ideas' cards. Use when the user asks to illustrate, draw, sketch, picture or make concept art for their ideas, « dessine mes idées », or for one idea of their board, especially when the project has a .mur-des-idees folder.
---

# Illustrating the Idea board

The user keeps their ideas on the Idea board, a Claude app you can't open. It exports itself to a file; you draw some of its ideas and prepare a folder the user imports in one click. Each picture lands in the work log of its idea. Read `references/handoff-format.md` first: it gives the files and their exact shape.

Explicit instructions from the user always win over this skill.

## 1. Read the board

- Read `<project>/.mur-des-idees/mur-des-idees.json`. If it's missing, ask the user to export it (Inspirations view, « Import, export ») or to turn on the up-to-date copy in the desktop app. Don't draw from memory of the project.
- Read the brief (`fiche`): the vision, the pillars, the tastes and the refusals set the art direction. Read the existing inspirations: their `retenu` says what look and mood the project is after.

## 2. Choose what to draw

- If the user named ideas, draw those. Otherwise propose a short list first (5 at most): ideas that are visual and not yet built (`etat` `idee`, `decider` or `encours`), each with one line on what you would draw. Wait for their pick.
- Skip ideas that are rules or numbers with nothing to see, and say so.

## 3. Draw

- One prompt per idea, written from the idea's text and the brief: subject, the moment or the mechanic made visible, composition, mood and lighting, and the project's style (from the brief and inspirations). Keep the style the same across every picture of one batch.
- Never copy a named work, character, logo or artist's style that the brief doesn't own; inspirations are principles, not looks.
- Generate with your image generation tool, 1–2 pictures per idea. Codex keeps generated images under `$CODEX_HOME/generated_images/` (usually `~/.codex/generated_images/<thread>/`): copy each one you keep into `.mur-des-idees/import/images/`, named after the idea.
- Look at each result before keeping it. If it misses the idea, refine the prompt once; if it still misses, keep the better one and say what's off.

## 4. Write the hand-off

Add an `illustrations` list to `.mur-des-idees/import/inspirations.json` (create the file if needed, keep entries already there): one entry per idea, with its `id`, the pictures, and a `note` saying what the picture shows and that it was generated (« Croquis généré par Codex : … »), in the board's language.

## 5. Report

List the ideas drawn, one line each, then say how to import (end of the reference). Mention that the pictures are generated sketches to react to, not final art.
