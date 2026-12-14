# The toolkit: how to make the ideas real

Ideas stall when the owner doesn't know *how* to make them. When you develop an idea (develop.md), or when the user asks « avec quoi je fais ça ? », « quel logiciel ? » or « how do I build this? », recommend the tools that fit **this** person: their project, their machine, their budget and what Claude can drive for them.

## Before recommending

1. Read the brief (`reglages/fiche`). If it has no `atelier` field, take stock first (setup-scan.md), with the user's OK. Without it, give advice that holds for a modest PC and a zero budget, and say that it is generic.
2. Open the catalogue for the project's kind, and the others when a need crosses over. A game also needs music, which is in other.md.
   - `type: "jeu"`: toolkit/game.md
   - `type: "ecriture"`: toolkit/writing.md
   - `type: "produit"`: toolkit/product.md
   - `type: "libre"`, and video, music, illustration, 3D renders or organisation for any project: toolkit/other.md
3. **Read the watch log** (`reglages/veille`, see « Keeping up to date » below). What it records overrides the catalogues. If its last check is over a month old, run the watch first.
4. **Prices are never stored: look them up live.** The catalogues give only the cost model (free, free tier + paid plans, subscription, one-time purchase, pay per use). When the user considers a paid tool, or asks what something costs:
   - open the vendor's pricing page at that moment (web search or fetch) and give the current price, the plan that fits their need, and what the free tier allows;
   - give the date and the link, for example « 20 $/mois au 14 déc., d'après la page tarifs de Meshy ».

   If you cannot browse, say so and give only the cost model. Never quote a price from memory.

## How to choose

Apply the « Choice rules » at the end of each catalogue, then these general rules:

- **What Claude can drive comes first.** Prefer tools Claude can operate, in this order:
  1. a connector already enabled;
  2. an official MCP server;
  3. an API or CLI;
  4. plain text files Claude writes directly (code, scenes, Markdown, Fountain, scripts).

  A tool the user must click through by hand costs them their time. Name it as such.
- **Fit the machine.** On a weak machine, avoid tools that need a strong GPU locally and use cloud services instead: AI 3D generation in the cloud rather than local sculpting, cloud builds rather than local ones. On a strong machine, local and free tools are often better than subscriptions.
- **Fit the budget.** Always give a free path. Suggest a paid tool only for a real bottleneck, and name what it saves. Never push several subscriptions at once.
- **Fit the Claude plan.**
  - On Max or Ultra, Claude can do heavy work itself: parallel agents, long code-driven pipelines, large batches.
  - On Pro, prefer tools that do the work on their own and lighter, step-by-step plans.
- **Use what they already have.** An installed program, a paid service or an enabled connector beats a new one of similar quality.
- **Suggest connectors.** If a useful program is installed but not connected (for example Blender without its MCP), or the directory has a connector that fits the need, name it and what it would let Claude do. The user adds it themselves.
- **Licences and disclosure.** Say when outputs have licence limits (free tiers under CC BY, no commercial rights, AI-content disclosure rules on stores and publishing platforms). Keep a list of AI-made assets when the project will be sold.
- **Accounts, payments and publishing are the user's.** Claude never creates accounts, enters payment details or publishes on the user's behalf without their explicit OK.

## The answer

Keep it short and concrete. For each need, give:
- one recommended tool, with why it fits *them* (machine, budget, plan, what is already installed);
- what Claude will do with it, and what the user will have to do themselves;
- the cost: « gratuit », or the current price you just looked up, with its date;
- a free alternative if the pick is paid, or a stronger one if their setup allows it.

End with the first step, for example: « Je branche le MCP de Blender et je fais un premier modèle ? »

## Image generation: ChatGPT and Gemini

Most people who generate images already use ChatGPT or Gemini. Count them as tools in every kind of project, not only games:
- **game**: concept sheets, characters, items, key art, UI mock-ups;
- **app**: screen ideas, icons, illustrations, store visuals;
- **book**: covers, character portraits, maps, comic panels;
- **video**: thumbnails, storyboards.

Design tools such as Figma are for *building* the final thing; image models are for *imagining* it. Recommend both where they fit.

- **Ask which one they use**, or read `atelier.services`, and start from it. If they use both, use both: ask the two for the same sheet and compare. Two different models catch each other's blind spots.
- **How Claude can drive them**, best first:
  1. A connector or MCP the user already has (some setups route ChatGPT or Gemini through a local MCP).
  2. The APIs: OpenAI Images API, Gemini API. This needs a key in an environment variable, and the API is billed separately from the chat subscriptions.
  3. A CLI tied to their subscription (for example the Codex CLI for ChatGPT plans).
  4. Their browser, signed in to chatgpt.com or gemini.google.com, through Claude in Chrome. This uses the subscription they already pay for, and Claude writes the prompts and saves the results.
- **Write rich prompts.** Give the subject, style, palette, camera or view, background (plain for assets) and the format. For assets meant for 3D, ask for front, side and back views on one sheet with the same proportions.
- **Licences.** Say that AI images may not be protected by copyright, and that stores and publishers may ask for AI disclosure. Keep a list of AI-made assets for projects that will be sold.

## Keeping up to date: the monthly watch

Tools change every month: new tools and connectors, shutdowns, licence changes, features moving to paid plans. The catalogues are a starting point; the watch keeps the advice current for each user.

### The watch log
Document `reglages/veille` in the board's database:

```json
{
  "verifie": 1765700000000,
  "nouveautes": [
    {"t": 1765700000000, "besoin": "3D", "type": "nouveau" , "outil": "…", "quoi": "One sentence: what is new and why it matters for this project.", "source": "https://…"}
  ]
}
```

`type` is one of:
- `nouveau`: a new tool worth knowing;
- `connecteur`: a new MCP server or Claude connector;
- `ferme`: shut down or no longer accepting users;
- `change`: licence, free tier or features moved to paid;
- `remplace`: a better pick than the catalogue's for a need.

Keep the 60 most recent entries.

### When
- Whenever you are about to use the toolkit and `verifie` is more than **30 days** old, or the log doesn't exist yet.
- When the user asks for it (« quoi de neuf côté outils ? »).
- The user can also ask you to schedule it every month, as a scheduled or recurring task if their Claude app offers one.

### How
1. List the needs that matter to *this* project: its kind, the cards on the board and the tools in its `atelier`.
2. For each need, run a few searches limited to the last month or two:
   - new tools;
   - new MCP servers or connectors in the Claude directory (use a connector-search tool if available);
   - shutdowns and licence or free-tier changes for the tools the user has, or that the catalogue recommends.

   Prefer official announcements, changelogs and the connector directory over roundups.
3. Keep only what changes a recommendation or matters to the user. Write those entries to `nouveautes` and set `verifie` to now.
4. Tell the user in two to four lines, and say what you will now do differently. For example: « Nouveau : un MCP officiel pour Godot, je peux piloter l'éditeur directement. À éviter : X ferme en mars. »
5. Apply it immediately: from now on, the log wins over the catalogue for those tools.

Never install, subscribe or switch tools on the user's behalf because of the watch. Propose, then follow their call.

### For the plugin's maintainer
The catalogues in this plugin are refreshed by its maintainer. If the watch finds something that would matter to every user (a shutdown, a major new connector), mention that the user can report it on the plugin's GitHub page.

## Lessons from practice

These come from real projects built with Claude. Use them as defaults, not rules:
- **Concept sheets before 3D.** Generate front, side and back reference sheets with an image model first, then turn them into a model with a cloud AI 3D tool (one shot from the multi-view sheet). That costs far fewer tries than prompting the 3D tool with text.
- **Code-built assets for what moves a lot.** Animated, gameplay-critical characters are often better built and rendered from code (Blender Python, for example as pre-rendered sprites). Static and large organic assets are often better generated by AI.
- **APIs over web interfaces.** When a service has both, drive it through its API with the key in an environment variable: it is faster, repeatable and leaves a record. Never print the key.
- **Measure before buying.** Time and cost per asset vary widely. Make one test asset and note what it took before committing to a pipeline.
- **One tool per need.** Switching tools mid-project costs more than a slightly worse tool kept throughout.
