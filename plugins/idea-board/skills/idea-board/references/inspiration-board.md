# Building an inspiration board

When the user gives an idea (a game, a story, a product) and asks you to gather inspirations for it (« fais-moi une planche d'inspiration », « cherche des jeux du genre », « what else does this? »), research it yourself and fill the `inspis` collection with illustrated entries linked to the cards. The result is a picture board the user can browse, not a report.

## 1. Frame the idea

- Read the brief (`reglages/fiche`), the cards and the existing `inspis`, so you don't add what is already there.
- Restate the idea in one line and name 3–5 search angles: the genre, the core mechanic or promise, the mood, the setting or period, and one angle outside the medium (history, a place, a film, art, music).
- If the idea is a single vague sentence and the brief is empty, ask one question about what matters most, then go. Don't interview the user.

## 2. Research

- Search the web for each angle: classics of the genre, recent and lesser-known works, and works from other media. Read real pages (store pages, reviews, wikis, encyclopedias), not only search snippets.
- For each candidate, find the **one precise thing** worth taking: a mechanic, a structure, a way of showing information, a mood, a character trait. Skip works you can't say that about.
- Prefer variety over a top-10 list: a mix of close matches, one or two surprising references, and at least one non-game source for a game.
- Aim for **8–12 entries**. Fewer strong ones beat many weak ones.

## 3. Pictures

The board is private to the user, so pictures are personal reference material. Still:
- Prefer, in this order: the user's own pictures; freely licensed or public-domain pictures (Wikimedia Commons, museum open-access collections); official promotional material (a game's store screenshots, key art, a film poster).
- Store pages are a good source for games: Steam's `store.steampowered.com/api/appdetails?appids=<id>` lists screenshots. Look at them (a contact sheet helps) and pick the ones that show the thing you retained, not a random one. Up to 2 per entry.
- Put the origin and, for free pictures, the credit and licence in `source`.
- Download each picture once, reduce it (at most 1920 px, JPEG), upload with `upload_asset`, and use the returned `{id, url}`.
- Downloading files needs the user's OK: ask once for the whole board, naming the sources, before the first download. If a site refuses automated downloads, try another source; never get around a block.
- Never pass a copyrighted picture off as free, and never reuse these pictures in anything public (a store page, a trailer, the project itself).
- No picture at all is fine: the card shows its initial.

## 4. Write the entries

One `inspis` document per work (section 2 of SKILL.md for the fields):
- `titre`: the work, or the work and what in it (« La boussole de Skyrim »).
- `type`: the closest of `jeu`, `film`, `perso`, `histoire`, `lieu`, `art`, `musique`, `autre`.
- `retenu`: one or two sentences in the board's language on what the project takes, as a principle. Never « copy X », never its names or look.
- `source`: studio or author and year, then the picture credit.
- `idees`: link the cards it feeds. If an inspiration suggests something the board doesn't have yet, don't create the card yourself: list it in your report as a possible idea.
- Write the entries in one `db_write` (no `ifVersion` for new documents), then the pictures in a second one if you uploaded them after.

## 5. Report

In a few lines: how many entries, grouped by type, each with what it brings in a few words; which cards got linked; the new ideas the research suggests, offered for the user to pin (capture.md); anything you couldn't get (a blocked picture). Then let the user prune: they delete what doesn't speak to them from the board.
