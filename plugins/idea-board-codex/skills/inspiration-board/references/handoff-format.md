# The hand-off between the Idea board and other assistants

The Idea board (« Mur des idées ») is a Claude artifact. Other assistants can't open it, so it talks to them through files in the project folder.

## The folder

```
<project>/.mur-des-idees/
  mur-des-idees.json      the board, written by the board (read it, never edit it)
  LISEZMOI.txt            the same explanation, for people
  import/                 what you prepare for the board
    inspirations.json
    images/…
  import-fait-<date>/     an import already done (leave it alone)
```

The board writes `mur-des-idees.json` itself when it runs as an installed desktop app with « Keep an up-to-date copy in the project folder » on. Otherwise the user downloads it from the board (Inspirations view, « Import, export ») and puts it there, or pastes it to you. If you can't find it, ask the user for it once; don't guess the board's content.

## Reading the board: `mur-des-idees.json`

```json
{
  "format": "idea-board-export", "version": 1,
  "projet": "project name", "langue": "fr" | "en", "genre": "jeu" | "ecriture" | "produit" | "libre",
  "fiche": { "vision", "pour", "piliers": [], "contraintes": [], "gouts": [], "refus": [], "inspirations": [] },
  "idees": [ { "id", "titre", "texte", "theme", "etat": "idee" | "decider" | "plustard" | "encours" | "fait" } ],
  "inspirations": [ { "titre", "type", "retenu", "source", "idees": [idea ids] } ],
  "retour": { … the shape below … }
}
```

- `fiche` is the project brief: respect `piliers` (pillars), `gouts` (tastes) and especially `refus` (hard no's).
- Write in the board's `langue`.

## Giving back: `import/inspirations.json`

```json
{
  "format": "idea-board-import",
  "version": 1,
  "inspirations": [
    {
      "titre": "The work, or the work and what in it",
      "type": "jeu",
      "retenu": "One or two sentences on what the project takes from it.",
      "source": "Studio or author, year. Picture: origin and credit.",
      "images": ["images/skyrim-compass.jpg"],
      "idees": ["idea id from mur-des-idees.json"]
    }
  ],
  "illustrations": [
    {
      "idee": "idea id from mur-des-idees.json",
      "note": "What the picture shows and how it was made.",
      "images": ["images/lantern-weapon-1.png"]
    }
  ]
}
```

- `type` is one of `jeu` (game), `film` (film or series), `perso` (character), `histoire` (history, folklore), `lieu` (place), `art`, `musique`, `autre`.
- `inspirations` become cards in the board's Inspirations view. `illustrations` are added to an idea's work log, with the pictures.
- Use idea **ids** from `mur-des-idees.json` in `idees` and `idee`. Titles also work, but an ambiguous title is dropped.
- `images` are paths relative to `import/`. PNG, JPEG or WebP; up to 12 per entry; the board shrinks them to 1920 px.
- Write the file as UTF-8 without a BOM (on Windows, PowerShell's `Set-Content` adds one; the board tolerates it, other readers may not).
- Either list may be left out. At most 60 entries per import.
- Text limits: `titre` 80 characters, `retenu` and `note` 600, `source` 300.
- If `import/` already holds an earlier `inspirations.json` the user hasn't imported, add to it rather than overwrite it.

## Telling the user

End by telling the user what is in `import/` and how to bring it in: in the board, Inspirations view, « Import, export », then « Read what was prepared » (desktop app) or « Choose the folder » (pick `.mur-des-idees/import`). Nothing reaches the board until they confirm there.
