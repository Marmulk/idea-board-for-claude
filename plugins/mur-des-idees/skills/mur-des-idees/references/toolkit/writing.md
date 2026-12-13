# Toolkit: writing a book, novel, comic or screenplay (with Claude)

Research done 14 Dec 2026. Prices "checked Dec 2026" were seen on the vendor page or in 2026 roundups that agree; anything else is marked **(unverified)**. Prices change often: re-check before paying. No affiliate links.

Format of each entry: **Name**: URL. What it's for. Price. Where it runs. **Claude:** how Claude can drive it. *Recommended in:* source.

Key idea for beginners: Claude works best on **plain-text files it can write directly** (Markdown, Fountain, LaTeX). Keep the manuscript in a folder of `.md` chapter files (or a Scrivener/Obsidian project), let Claude edit there, and only move into a GUI formatter at the end.

---

## 1. Writing and manuscript tools

- **Markdown files + a folder** (any editor, e.g. VS Code, Typora): the zero-cost manuscript. Free. Local. **Claude:** writes/edits the files itself in Claude Code (no connector needed); Pandoc turns them into DOCX/EPUB/PDF (section 6). *Recommended in:* r/writing threads on plain-text workflows (unverified), Pandoc docs.
- **Obsidian**: https://obsidian.md. Markdown notes vault, good for drafts + story bible with links between characters/places. Free for personal use; Sync and Publish are paid add-ons (unverified amounts). Local (any PC). **Claude:** the vault is just Markdown files, so Claude edits it directly; community MCP servers exist (e.g. `bbdaniels/obsidian-mcp-server` on PyPI, `cyanheads/obsidian-mcp-server` via the Local REST API plugin); none official, not in Claude's directory as far as seen. *Recommended in:* https://pypi.org/project/obsidian-mcp-server, r/worldbuilding (unverified).
- **Scrivener 3**: https://www.literatureandlatte.com/scrivener. The long-form classic: binder of scenes, corkboard, compile to DOCX/EPUB/PDF. iOS US$23.99 (checked Dec 2026); Mac/Windows ~US$59.99 one-time each **(unverified, store page hides it)**; 30-day trial of actual use. Local; Mac/Windows/iOS. **Claude:** community MCP `scrivener-mcp` (WritersLogic, `claude mcp add -s user scrivener -- npx scrivener-mcp`, 60+ tools); another one refuses to write while Scrivener is open (close the app first). Not official. *Recommended in:* https://kindlepreneur.com/best-book-writing-software/, https://mcpservers.org/servers/writerslogic/scrivener-mcp.
- **Google Docs**: https://docs.google.com. Free drafting + comments, easy to share with beta readers. Free. Cloud. **Claude:** official Google Docs / Drive connectors in the Claude directory (read, update, comment). *Recommended in:* https://reedsy.com/blog/book-writing-software/.
- **Reedsy Studio**: https://reedsy.com/studio. Free browser writer + formatter (EPUB/print PDF), goals, collaboration. Free; Studio Essential US$4.99/mo, Outlining US$7.99/mo (2026 roundups). Cloud. **Claude:** no API/MCP; import DOCX that Claude produced, or manual. *Recommended in:* https://publishing.co.uk/guides/atticus-vs-reedsy-studio/.
- **Plottr**: https://plottr.com. Visual outliner (timeline of plotlines, beat templates such as Save the Cat, Hero's Journey). US$60/yr or US$150 lifetime; Pro US$99/yr; 30-day trial (checked Dec 2026 on plottr.com/pricing). Local, Mac/Windows. **Claude:** manual only; Claude can write the outline as Markdown first and you paste it in. *Recommended in:* https://kindlepreneur.com/best-book-writing-software/.
- **Campfire**: https://www.campfirewriting.com. Modular story bible (characters, maps, timelines, magic systems) + manuscript. Free tier; all modules ~US$12.50/mo, US$125/yr or US$375 lifetime **(unverified, 2025 figure)**. Cloud + desktop. **Claude:** manual only (no public API seen). *Recommended in:* https://kindlepreneur.com/campfire-review/.
- **Notion**: https://notion.so. Database-style story bible, scene tracker, submission tracker. Free plan; paid plans exist (unverified price). Cloud. **Claude:** official Notion connector in the Claude directory (remote MCP `https://mcp.notion.com/mcp`); the old npm `notion-mcp-server` is deprecated. *Recommended in:* https://claude.com/marketplace/connectors/notion, https://developers.notion.com/docs/get-started-with-mcp.

## 2. Screenwriting

Write in **Fountain** (https://fountain.io), a plain-text screenplay format: Claude can write `.fountain` files directly, and every tool below imports them.

- **WriterSolo**: https://www.writersolo.com. Full desktop screenwriting app, offline (WriterDuet's solo sibling). Pay-what-you-want from $0. Local; Windows/Mac/Linux. **Claude:** opens/saves Fountain and FDX, so Claude writes `.fountain`, you open it. *Recommended in:* https://nofilmschool.com/writersolo-screenwriting-software.
- **Trelby**: https://www.trelby.org. Open-source screenwriting app. Free. Local; Windows/Linux. **Claude:** imports Fountain/text; manual otherwise. *Recommended in:* https://www.scriptreaderpro.com/free-screenwriting-software/.
- **Fade In**: https://www.fadeinpro.com. Pro screenwriting at a fair price, used in industry; production tools. US$79.95 one-time, free watermarked demo (checked Dec 2026). Local; Windows/Mac/Linux/mobile. **Claude:** Fountain import/export. *Recommended in:* https://nofilmschool.com/best-screenwriting-software.
- **Highland Pro / Highland 2**: https://quoteunquoteapps.com/highland-2. Mac/iOS plain-text (Fountain-native) screenwriting, by the creator of Fountain. Highland 2 free with watermark, Pro unlock; Highland Pro ~US$59.99/yr **(unverified)**. Local, Mac only. **Claude:** native Fountain = Claude's files open as is. *Recommended in:* https://apps.apple.com/us/app/highland-pro/id6612007609.
- **Final Draft 13**: https://www.finaldraft.com. Industry standard (.fdx) expected by many studios/contests. US$199.99 one-time (was 249.99; checked Dec 2026). Local; Windows/Mac. **Claude:** imports Fountain; FDX is XML, which Claude can write but test-open it. *Recommended in:* https://www.studiobinder.com/blog/screenwriting-software/.
- **screenplaywriter-mcp** (community MCP): https://mcpservers.org/servers/mrfentmen/screenplaywriter-mcp. Lets Claude parse Fountain, list characters, estimate runtime, write scenes. Free (npx). Local. Unofficial, small project: test on a copy.

## 3. Worldbuilding, maps, timelines

- **World Anvil**: https://www.worldanvil.com. Online world wiki (articles, maps, timelines, family trees), popular with fantasy writers and GMs. Free tier; Master ~US$6.50/mo or US$58/yr **(unverified, 2025 figure)**. Cloud. **Claude:** has a public API (Boromir API, unverified scope); otherwise Claude writes articles in Markdown/BBCode you paste. *Recommended in:* https://kindlepreneur.com/campfire-vs-world-anvil/.
- **Inkarnate**: https://inkarnate.com. Browser fantasy map maker, world to city scale. Free (watermark, limited res); Pro ~US$5/mo or US$25/yr **(unverified; some roundups give higher tiers)**; commercial-use terms depend on plan, read the FAQ. Cloud. **Claude:** manual only. *Recommended in:* https://bookriot.com/best-fantasy-map-generators/, https://inkarnate.com/faq.
- **Wonderdraft**: https://www.wonderdraft.net. Desktop world/region map maker; commercial rights to your maps. US$29.99 one-time (several roundups). Local; Windows/Mac/Linux, modest GPU. **Claude:** manual only. *Recommended in:* https://www.pcgamer.com/create-the-fantasy-map-of-your-dreams-with-wonderdraft, r/wonderdraft.
- **Azgaar's Fantasy Map Generator**: https://azgaar.github.io/Fantasy-Map-Generator. Procedural continents, states, cultures, routes. Free, open source. Browser (local). **Claude:** exports JSON/GeoJSON that Claude can read to keep names/places consistent. *Recommended in:* https://www.worldanvil.com/academy/fantasy-map-making-tools-tips (unverified mention), r/worldbuilding (unverified).
- **Aeon Timeline 3**: https://www.aeontimeline.com. Timelines with character ages, relationships, story arcs; syncs with Scrivener. US$65 one-time with 12 months of updates, up to 5 devices (vendor page, Dec 2026; a subscription option also exists). Local; Mac/Windows/iOS. **Claude:** imports CSV, so Claude can build the event list as CSV. *Recommended in:* https://www.aeontimeline.com/pricing.
- **Obsidian + Canvas** (see section 1): free alternative story bible with a visual board; Claude edits the Markdown/`.canvas` JSON directly.

## 4. Editing and style

Caution: run these on your own text; they flag, you decide. Claude can do a first critique pass itself, but a second, independent checker catches different things.

- **ProWritingAid**: https://prowritingaid.com. Fiction-aware reports (pacing, dialogue tags, repeats, sticky sentences); Scrivener/Word/Docs plug-ins. Free 500-word checks; Premium ~US$10/mo annual (~US$120/yr), lifetime offer exists (2026 roundups). Cloud + desktop add-ins. **Claude:** has a business API **(unverified for individuals)**; manual otherwise. *Recommended in:* https://kindlepreneur.com/best-writing-tools/, https://eesel.ai/blog/grammarly-alternatives.
- **Hemingway Editor**: https://hemingwayapp.com. Readability: long sentences, adverbs, passive voice. Web version free; desktop US$19.99 one-time; Plus (AI) US$10/mo (2026 roundups). **Claude:** manual (paste). *Recommended in:* https://flowith.io/blog/6-best-grammarly-alternatives-cost-less-do-more-2026.
- **LanguageTool**: https://languagetool.org. Multilingual grammar/style (good French, German, Spanish), open-source core. Free tier; Premium ~US$5–7.50/mo annual. Cloud, or self-host the free server (Java). **Claude:** public HTTP API (`/v2/check`), and a self-hosted server Claude can call from a script; community MCP servers exist (unverified quality). *Recommended in:* https://dev.to/onsen/best-grammarly-alternatives-2026-7-top-picks-1658.
- **Antidote 12 (Druide)**: https://www.antidote.info. The reference French corrector + dictionaries + style guides; English module optional. Subscription only for new buyers (Antidote+): ~59 €/yr one language, ~89 € bilingual, ~99–149 € family **(unverified, 2024–25 figures)**. Local (Windows/Mac/Linux) + web + mobile. **Claude:** manual only (works inside Word, Docs, browsers). *Recommended in:* https://lecafedugeek.fr/antidote-adopte-desormais-un-modele-dabonnement-annuel-laissant-derriere-les-licences-a-vie/, https://www.macg.co/tags/antidote.
- **Grammarly**: https://grammarly.com. General proofreading; strong free tier. Free; Pro ~US$12/mo annual. Cloud. **Claude:** manual. Less fiction-oriented than ProWritingAid. *Recommended in:* https://eesel.ai/blog/grammarly-alternatives.
- **Vale** (style linter): https://vale.sh. Open-source CLI that checks Markdown against rule sets (cliches, house style). Free. Local. **Claude:** CLI, Claude runs it and fixes flags. Niche, more for technical writers.

## 5. Covers, illustration, comics and lettering

- **Canva**: https://www.canva.com. Covers, social graphics, simple interior layouts, KDP-size templates. Free; Pro ~US$15/mo or ~US$120/yr **(unverified, pricing page blocked)**. Cloud. **Claude:** official Canva connector in the Claude directory (`https://mcp.canva.com/mcp`): create, edit, resize, export designs. Check license of stock elements used on a cover. *Recommended in:* https://www.canva.dev/docs/connect/canva-mcp-server-setup, https://www.canva.com/ai-connector/claude/.
- **Clip Studio Paint 5**: https://www.clipstudio.net. The comic/manga/webtoon standard: panels, rulers, balloons, 3D poses, webtoon export. PRO US$63 or EX US$277 one-time; or PRO US$4.49/mo (US$26.99/yr), EX US$8.99/mo (US$76.99/yr) (Celsys, 2026). Local; Windows/Mac/iPad/Android, pen tablet advised. **Claude:** manual only (Claude can write the script, page breakdowns, balloon text). *Recommended in:* https://www.clipstudio.net/en/news/202603/11_01/.
- **Krita**: https://krita.org. Free open-source painting app with comic panel templates and vector balloons. Free. Local; Windows/Mac/Linux; tablet advised. **Claude:** Python scripting API (Claude can write scripts e.g. batch export), otherwise manual. *Recommended in:* https://alternativeto.net/software/inkarnate (Krita often listed), r/comics (unverified).
- **Affinity (Designer/Photo/Publisher)**: https://www.affinity.studio. Pro layout for print covers and comic lettering. Now free with a Canva account since late 2025 **(unverified)**. Local. **Claude:** manual.
- **Blambot fonts**: https://blambot.com. Comic lettering fonts; many free for indie use, paid licenses for commercial. **Claude:** n/a (asset).
- **AI image tools** (Midjourney, ChatGPT/GPT image, Gemini/Nano Banana, Adobe Firefly): fast concept art and mood boards. Caveats: (1) a paid plan's commercial license is not copyright: raw AI images are generally not copyrightable in the US (Zarya of the Dawn decision; others may reuse them); (2) KDP counts an AI cover as "AI-generated" and requires disclosure; (3) Royal Road grants no exceptions for AI cover art (per its policy summary); (4) many readers and SFWA members dislike AI covers. Safer: use AI for ideation, then a human designer or your own art. Adobe Firefly markets itself as trained on licensed content. **Claude:** Adobe and Canva connectors can generate/edit images; others via API. *Sources:* https://selfpublishingadvice.org/ai-art-indie-authors, https://www.sfwa.org/?p=42687.

## 6. Formatting, export, audiobook

- **Pandoc**: https://pandoc.org. Converts Markdown to DOCX (agent/editor submissions in standard manuscript format), EPUB, PDF (via LaTeX), HTML. Free, open source. Local CLI. **Claude:** CLI, the best fit: Claude writes Markdown + a YAML metadata file + a reference.docx and runs `pandoc` itself. *Recommended in:* https://pandoc.org/epub.html.
- **LaTeX** (TeX Live / MiKTeX, or Overleaf https://overleaf.com): beautiful print interiors (memoir class), poetry, technical books. Free (Overleaf free tier). Local or cloud. **Claude:** writes `.tex` directly and compiles it. Learning curve if you edit by hand.
- **Atticus**: https://www.atticus.io. Write + format ebook and print, cross-platform. US$147 one-time (all 2026 roundups agree). Browser/desktop; Windows/Mac/Linux/Chromebook. **Claude:** imports DOCX; manual formatting. *Recommended in:* https://kindlepreneur.com/atticus-vs-vellum/.
- **Vellum**: https://vellum.pub. The prettiest one-click ebook/print formatting. Ebooks US$199.99, Press (print) US$249.99 one-time (2026 roundups). Mac only (Windows users rent a Mac in the cloud, or pick Atticus). **Claude:** imports DOCX; manual. *Recommended in:* https://kindlepreneur.com/vellum-software-review/.
- **Reedsy Studio** (see section 1): free EPUB + print PDF export.
- **Kindle Create**: https://kdp.amazon.com/en_US/help/topic/G202131100 (unverified URL). Amazon's free formatter, fine for simple novels. Free. Local. Manual.
- **EPUBCheck**: https://www.w3.org/publishing/epubcheck/. Validates EPUB files before upload. Free CLI (Java). **Claude:** runs it after Pandoc.
- **ElevenLabs** (+ ElevenReader / Audiobooks): https://elevenlabs.io. AI narration and voice cloning; ElevenReader publishing. Free ~10k characters/month without commercial rights; Starter ~US$5, Creator ~US$22, Pro ~US$99/mo; credits vary by source (checked Dec 2026, numbers conflict). Cloud. **Claude:** official REST API and an official ElevenLabs MCP server (`elevenlabs-mcp`, unverified if in the directory). *Sources:* https://elevenlabs.io/pricing, https://elevenreader.io/blog/pricing-for-ai-audiobooks.
- **ACX rule (Audible)**: standard ACX submissions must be **human-narrated** unless Amazon authorizes; self-made TTS/AI audio is prohibited there (ACX requirements updated Apr 2026). The AI route to Audible is **KDP Virtual Voice** (Amazon's own voices, invite-only beta, US, mostly for KDP ebooks). Other stores (Google Play, Kobo, Spotify via some distributors) accept disclosed AI narration; check each. *Sources:* https://www.inkfluenceai.com/learn/where-to-sell-an-ai-audiobook, https://janefriedman.com/acx-audible-rolls-out-new-ai-narration-program/, https://kdp.amazon.com/help/topic/GWHSFAK69P2537YR.

## 7. Publishing and distribution, beta readers

- **Amazon KDP**: https://kdp.amazon.com. Ebook + paperback + hardcover on Amazon; KDP Select (exclusive) for Kindle Unlimited. Free to publish; royalties 35/70 % ebook, ~60 % minus print for paperback. Cloud. **Claude:** no API; Claude prepares files, metadata, blurb, keywords, categories; you upload. AI disclosure required (section 9). Daily title-upload cap exists. *Source:* https://authorsguild.org/news/amazon-adds-to-kdp-generative-ai-policy-caps-daily-self-publishing-uploads/.
- **IngramSpark**: https://www.ingramspark.com. Print distribution to bookstores/libraries worldwide. Free setup; market access fee rose to 1.875 % (Feb 2026); revisions now free (2026 sources). **Claude:** manual. *Source:* https://janefriedman.com/ingramspark-will-increase-pricing-in-2026/.
- **Draft2Digital**: https://draft2digital.com. "Go wide": ebooks to Apple, Kobo, B&N, libraries, plus print. ~10 % of list per sale; since Apr 2026 a US$20 one-time activation fee and a yearly maintenance fee for low-earning accounts (amount disputed). **Claude:** manual. *Source:* https://selfpublishingadvice.org/what-the-draft2digital-fee-changes-mean-for-you-in-2026/.
- **Kobo Writing Life**: https://www.kobo.com/writinglife. Direct to Kobo (strong in Canada, France via Fnac). Free. Manual.
- **Wattpad**: https://www.wattpad.com. Free serial reading app, young audience, romance/fanfic. Free. Manual. AI rules: not found (unverified).
- **Royal Road**: https://www.royalroad.com. Web serials, LitRPG/progression fantasy; Patreon funnel. Free. Requires tags for AI-assisted / AI-generated / AI-translated works (tagging does not lower visibility); no AI cover exceptions. Manual. *Source:* https://www.royalroad.com/blog/57.
- **WEBTOON Canvas**: https://www.webtoons.com/en/canvas. Self-publish vertical comics; ad revenue share program. Free. Manual. Terms updated Jan 2026. Also **Tapas** and **GlobalComix** (removed fully AI-generated works, Mar 2026).
- **French self-publishing**: **BoD** (https://www.bod.fr), **Librinova** (https://www.librinova.com, bridge to publishers), **Bookelis**, **TheBookEdition**, **Iggybook**: packs for French bookstore distribution (2024 figures: BoD from 39 €, Librinova from 229 €). *Source:* https://publiersonlivre.fr/comparatif-des-plateformes-dauto-edition-et-auto-publication-en-ligne-librinova-iggybook-publishroom-et-lulu/.
- **Beta readers / critique**: r/BetaReaders (https://reddit.com/r/BetaReaders), Goodreads beta-reader groups (~30k members, 2026), **Critique Circle** (https://critiquecircle.com, free, credit-based), **Scribophile** (https://www.scribophile.com, free + premium), **BookSirens** / **StoryOrigin** for ARC readers (unverified current status). Paid beta reads ~US$150 per manuscript (EFA 2026, per a guide). *Sources:* https://hmdpublishing.com/blog/how-to-find-beta-readers, https://selfpublishingadvice.org/wp-content/uploads/2026/12/Beta-Reader-Toolkit-ALLi.pdf.
- **QueryTracker**: https://querytracker.net. Track literary agents and queries (traditional route). Free; premium ~US$25/yr (unverified). Manual. Also **Manuscript Wish List** (https://www.manuscriptwishlist.com).

## 8. Inspiration and craft references

- **Reddit**: r/writing, r/selfpublish, r/fantasywriters, r/worldbuilding, r/Screenwriting, r/KDP, r/comics, r/webtoons, r/RoyalRoad, r/PubTips (query letter critiques). Read the rules: many ban AI-generated posts.
- **TV Tropes**: https://tvtropes.org. Catalogue of story conventions, good for spotting clichés (Claude can fetch pages).
- **Story structure**: Save the Cat beat sheets (https://savethecat.com), Reedsy's guides (https://reedsy.com/blog), Brandon Sanderson's free BYU lectures (YouTube), Kindlepreneur (https://kindlepreneur.com), Writing Excuses podcast.
- **Script libraries**: The Script Lab / IMSDb (https://imsdb.com), Script Slug (https://www.scriptslug.com), BBC Writersroom script library (https://www.bbc.co.uk/writers/scripts). Read real scripts before writing one.
- **Industry news**: Jane Friedman's blog (https://janefriedman.com), ALLi (https://selfpublishingadvice.org), Authors Guild (https://authorsguild.org).
- **French**: Livres Hebdo (https://www.livreshebdo.fr), Société des Gens de Lettres (https://www.sgdl.org) for contracts and rights.

---

## 9. Honest caveats on AI use in publishing

- **KDP**: you must tell Amazon when text, images (covers included) or translations are **AI-generated**; **AI-assisted** (you wrote it, AI edited/brainstormed) needs no disclosure. The answer is private (not shown to readers). Non-disclosure can lead to removal or account suspension (2025–26 reports). Source: https://kdp.amazon.com/help/topic/G200672390, https://authorsguild.org/news/amazons-new-disclosure-policy-for-ai-generated-book-content/.
- **Copyright**: text/images produced by AI without enough human creative control are generally not protected in the US; your own writing and arrangement are. Keep drafts showing your work.
- **Audio**: ACX = human narration only; AI narration only via Amazon Virtual Voice or other stores.
- **Platforms and communities**: Royal Road tags; GlobalComix removed fully AI works; contests, agents and many publishers ask about AI use (some refuse it). Never pass off AI-written text as fully your own when asked.
- **Readers**: an "AI slop" backlash is real in genre communities; transparent, limited use (research, structure, proofreading) is better received than AI prose or AI covers.
- **Claude's role**: best used as editor, researcher, structure coach, formatter and file-builder. If Claude drafts prose, that text counts as AI-generated for KDP.

## 10. Choice rules

**By budget**
- Zero: Markdown (or Google Docs) + Obsidian for the bible + WriterSolo/Trelby for scripts + Azgaar maps + LanguageTool free + Hemingway web + Pandoc/Reedsy Studio for EPUB/PDF + Canva free + Krita for comics + KDP/D2D/Royal Road/Webtoon to publish + r/BetaReaders/Critique Circle.
- Small (under ~150 € total): add one-time buys: Scrivener (~60 $) or Fade In (79.95 $), Wonderdraft (29.99 $), Aeon Timeline (65 $), Clip Studio PRO (63 $ or 27 $/yr), Hemingway desktop (19.99 $). Atticus (147 $) if you format several books on Windows.
- More: Vellum (Mac, 200–250 $), ProWritingAid Premium, Final Draft (199.99 $) if targeting US studios, Clip Studio EX for multi-page comics, a human cover designer and editor (the best money spent), ElevenLabs Creator for non-Audible audio.

**By language**
- French writer: Antidote is the default corrector (subscription); LanguageTool as free backup and the only one Claude can call by API. Publish in French through KDP + Kobo (Fnac) + BoD or Librinova for bookstores; check French rules on dépôt légal and ISBN (AFNIL) (unverified details). Claude can write and correct French well but Antidote catches typographic rules (espaces insécables, guillemets « »).
- English writer: ProWritingAid (fiction) or Grammarly; the US/UK self-publishing ecosystem above.

**By target**
- Self-publish ebook/print: write in Markdown/Scrivener → Claude + Pandoc or Atticus/Vellum → KDP (Select if you want Kindle Unlimited) or "wide" via D2D + IngramSpark for print.
- Agents / traditional: standard manuscript DOCX (Pandoc reference.docx, 12 pt, double-spaced), QueryTracker, r/PubTips for query critiques; no formatter purchase needed; disclose AI use honestly if asked.
- Web serial: Royal Road (LitRPG/fantasy) or Wattpad (romance, YA); WEBTOON Canvas/Tapas for comics; post on a schedule, build a buffer; tag AI use where required.
- Screenplay: Fountain files written with Claude → WriterSolo/Highland/Fade In for PDF; Final Draft only when a buyer requires .fdx.
- Comic: Claude writes the full script (page/panel breakdown, balloon text) → Clip Studio Paint or Krita → Webtoon or print via KDP/IngramSpark.

**By Claude plan** (plans as of Dec 2026: Pro ~US$20/mo; Max US$100/mo = 5× Pro; Ultra = former Max 20×, 10× Pro weekly, reported ~US$200/mo (unverified); source https://claude.com/changelog/ultra-plan)
- Pro: chapter-by-chapter work: outlines, critique passes, research, blurbs, metadata, one Pandoc build at a time. Connectors (Google Docs, Notion, Canva) work on paid plans. Expect to hit limits on whole-manuscript passes.
- Max: whole-manuscript consistency checks (names, timeline, continuity across 100k words), story bible maintenance in Obsidian/Notion, regular builds of EPUB/PDF/DOCX, cover iterations through Canva.
- Ultra: long multi-agent sessions (parallel chapter critiques, full screenplay revision, translation drafts to review by a human, audiobook script prep via the ElevenLabs API) without rationing.
- Any plan: Claude cannot click Upload on KDP/ACX/D2D, accept their terms or enter payment details; you do those steps.
