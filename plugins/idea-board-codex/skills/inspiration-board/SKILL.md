---
name: inspiration-board
description: Build an illustrated inspiration board for a project idea (a game, a story, a product) and hand it to the user's Idea board (« Mur des idées »). Use when the user gives an idea and asks for an inspiration board, a mood board, references, « jeux du genre », similar games or works, or what other works do well, especially when the project has a .mur-des-idees folder.
---

# Inspiration board for the Idea board

The user keeps their ideas on the Idea board, a Claude app you can't open. You research inspirations for an idea, gather pictures, and prepare a folder the user imports into the board in one click. Read `references/handoff-format.md` first: it gives the files and their exact shape.

Explicit instructions from the user always win over this skill.

## 1. Frame the idea

- Look for `<project>/.mur-des-idees/mur-des-idees.json`. If it exists, read the brief (`fiche`), the ideas and the existing inspirations, so you fit the project and don't repeat what's there. If it doesn't, work from what the user says, and mention once that exporting the board would let you link inspirations to their ideas.
- Restate the idea in one line and pick 3–5 search angles: the genre, the core mechanic or promise, the mood, the setting or period, and one angle outside the medium (history, a place, a film, art, music).
- If the idea is a single vague sentence and there's no brief, ask one question about what matters most, then go.

## 2. Research

- Search the web for each angle: classics, recent and lesser-known works, and works from other media. Read real pages (store pages, reviews, wikis, encyclopedias), not just search snippets.
- For each candidate, name the **one precise thing** worth taking: a mechanic, a structure, a way of showing information, a mood. Skip works you can't say that about.
- Aim for 8–12 varied entries: close matches, one or two surprising references, at least one non-game source for a game.
- Never put anything that clashes with the brief's `refus`.

## 3. Pictures

The board is private to the user: pictures are personal reference material.
- Prefer, in this order: pictures the user gives; freely licensed or public-domain ones (Wikimedia Commons, museum open-access collections); official promotional material (store screenshots, key art, posters).
- For games, Steam's `https://store.steampowered.com/api/appdetails?appids=<id>` lists screenshots. Look at them and keep the 1–2 that show the thing you retained.
- Ask the user once before downloading, naming the sources. If a site blocks automated downloads, use another source; never get around a block.
- Save them under `.mur-des-idees/import/images/` with short descriptive names. Put origin and credit in `source`. Never present a copyrighted picture as free.
- An entry with no picture is fine.

## 4. Write the hand-off

Write `.mur-des-idees/import/inspirations.json` with an `inspirations` list (see the reference). Link each entry to idea ids from the export when it clearly feeds them. Ideas the research suggests that aren't on the board yet go in your report, not in the file.

## 5. Report

A few lines: how many entries, grouped by type, each with what it brings; which ideas they're linked to; new ideas worth adding; anything you couldn't get. Then say how to import (end of the reference).
