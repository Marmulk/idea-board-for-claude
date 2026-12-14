# Toolkit guide: making a video game with Claude (Dec 2026)

Who this is for: solo devs or tiny teams, often beginners, who let Claude (Claude Code + MCP connectors, APIs, CLIs) do most of the technical work.
How it was researched: web searches and page fetches on 14 Dec 2026. **Reddit could not be read directly** (the research tools are blocked from reddit.com), so "where recommended" points to GitHub awesome-lists, official docs, trade press and roundups. Many 2026 roundups are written by vendors (e.g. 3D AI Studio, Meshy), so their rankings are biased. Prices are not listed: check the vendor's live pricing page when the user asks.

Legend. **PC**: "weak OK" = runs on integrated graphics / 8 GB RAM; "mid" = any dedicated GPU, 16 GB RAM; "strong GPU" = 12 GB+ VRAM, 32 GB RAM. **Claude**: how Claude can drive the tool.

---

## 1. Game engines

| Tool | For | Cost | Local / PC | How Claude drives it | Where recommended |
|---|---|---|---|---|---|
| **Godot 4.x** — godotengine.org | 2D and light/mid 3D; GDScript (Python-like) or C# | Free, MIT licence | Local, ~50 MB download. Weak OK for 2D (Compatibility renderer); mid for 3D (Forward+) | Text scenes (.tscn) and scripts Claude can edit directly; **headless CLI** (`godot --headless --script`) for tests and exports; community MCPs: `@coding-solo/godot-mcp` (`claude mcp add godot -- npx @coding-solo/godot-mcp`), Godot-MCP Enhanced, Godot MCP Pro. No official MCP | awesome-gamedev (github.com/Calinou/awesome-gamedev); gamedevproducer.com "best engine for a solo developer (2026)"; meshy.ai/blog/godot-vs-unity |
| **Unity 6** — unity.com | 2D/3D, mobile, consoles; C# | Free tier + paid plans (Personal is free up to a revenue/funding cap) | Local; mid PC, 16 GB RAM advised (unverified) | **Official Unity Plugin for Claude Code** (Sep 2026): Unity CLI + Unity MCP server + skills. Third-party guides (Oct–Nov 2026) say CLI/MCP/plugin are free; the in-editor AI Assistant uses paid credits | unity.com/blog/unity-plugin-for-claude-code; unity.com/blog/unity-ai-mcp-how-to-get-started; strayspark.studio "is Unity MCP free 2026" |
| **Unreal Engine 5.7/5.8** — unrealengine.com | High-end 3D, realistic visuals; Blueprints/C++ | Free, royalty above a revenue threshold | Local; **strong GPU**: Epic recommends 32 GB RAM, 8 GB+ VRAM, quad-core 2.5 GHz; projects are 10s of GB | **Official Unreal MCP** plugin inside the editor (Epic docs "Unreal MCP in Unreal Editor"; experimental), plus Python in-editor and community servers (`unrealmcp` on PyPI, runreal/unreal-mcp) | dev.epicgames.com docs; gamedevhub.dev engine guide |
| **GameMaker** — gamemaker.io | 2D only, very beginner-friendly; GML | Free for non-commercial use; one-time purchase to sell; new runtime GMRT announced free for commercial use from 1 Jan 2027 | Local; weak OK | Project files are JSON + GML text, Claude can edit them; no official MCP found; builds via IDE (CLI "Igor" exists, unverified for beginners) | gamingonlinux.com (Oct 2026); pocketgamer.biz; gamedeveloper.com |
| **Defold** — defold.com | Light 2D (and growing 3D), small web/mobile builds; Lua | Free (source-available licence) | Local; weak OK | Text project files + Lua; editor HTTP API and editor scripts expanded in 1.13.1 (Aug 2026); bob.jar CLI builds. No MCP found | defold.com blog (H1 2026, 1.13.1) |
| **Bevy** — bevyengine.org | Code-only engine in Rust (ECS); no full editor yet (unverified for Dec 2026) | Free, MIT/Apache | Local; mid PC (Rust compile times) | Pure code + `cargo` CLI: Claude handles it well, but Rust compile errors cost many turns; not for beginners | awesome-gamedev; gamedevhub.dev |

Notes: for a beginner who lets Claude write the code, the deciding factor is "can Claude read and run everything as text?". Godot (text scenes + headless runs) and Unity (official plugin) are the best fits; Unreal's Blueprints are binary assets, so Claude works mostly through the MCP or C++.

---

## 2. 3D: modelling, AI generation, rigging and animation

| Tool | For | Cost | Local / PC | How Claude drives it | Where recommended |
|---|---|---|---|---|---|
| **Blender** — blender.org | Modelling, sculpting, UV, texturing, rigging, rendering sprites from 3D | Free (GPL) | Local; weak OK for low-poly, strong GPU for sculpting/Cycles | **Official Blender Lab MCP** (Blender 5.1+, v1.0.3 Sep 2026; listed in Claude's connectors at claude.com/connectors/blender); community "MCP for Blender" (ex blender-mcp, also links Poly Haven, Sketchfab, Hyper3D); headless `blender -b --python` scripts | blender.org/lab/mcp-server; awesome-gamedev; strayspark.studio Blender MCP comparison 2026 |
| **Meshy** — meshy.ai | Text/image → textured 3D, remesh, **auto-rig + animation library** | Free tier + paid plans (free tier: downloads limited, outputs CC BY 4.0; API on paid plans only) | Cloud; weak OK | **Official MCP** (github.com/meshy-dev/meshy-mcp-server; hosted remote endpoint mcp.meshy.ai/mcp); REST API. Note: model `meshy-7` stops on 31 Dec 2026, switch to `meshy-7.5` | docs.meshy.ai/api/remote-mcp; levelup.gitconnected.com 2026 roundup; andrew.ooo 2026 game assets |
| **Tripo** — tripo3d.ai | Fast image/text → 3D, auto-rig; cheap API | Free tier + paid plans (free tier: public non-commercial models); API pay per use | Cloud; weak OK | REST API (tripo3d.ai/api); no official MCP found (unverified) | 3daistudio.com pricing compare (1 Nov 2026); wavespeed.ai review |
| **Rodin / Hyper3D** — hyper3d.ai | Highest-quality "hero" assets | Paid subscription; API needs a higher business plan | Cloud; weak OK | REST API; reachable through the community "MCP for Blender" (Hyper3D integration) | indiehackers.com "tested 9" 2026; 3daistudio.com |
| **Hunyuan3D 2.x (Tencent)** — github.com/Tencent/Hunyuan3D-2 | Open-weights image → 3D | Free (open weights) to self-host (licence excludes EU, UK, South Korea); cloud pay per use on Tencent Cloud | Local: **strong GPU** — shape 6–10 GB VRAM, texturing ~20 GB+ (user reports); or cloud | ComfyUI workflows (ComfyUI has an API Claude can call); Python scripts | docs.comfy.org Hunyuan3D tutorial; andrew.ooo |
| **TRELLIS.2 (Microsoft)** — github.com/microsoft/TRELLIS | Open-weights image → 3D, MIT licence | Free | Local: 8 GB VRAM low-res, 16 GB+ for textured (unofficial figures) | ComfyUI nodes / Python | docs.comfy.org/tutorials/3d/trellis2; cinevva 2026 timeline |
| **Mixamo** — mixamo.com | Free auto-rig + large mocap animation library for humanoids | Free with Adobe account; described as "maintenance mode" (Jul 2026 guide, unverified) | Cloud; weak OK | Manual only (no public API) | cinevva "free character animations & rigging (2026)" |
| **Cascadeur** — cascadeur.com | Physics-assisted keyframe animation, AI posing | Free tier + paid plans (free tier: non-commercial; Indie plan adds FBX export) | Local; mid PC | Manual only (Python scripting exists, unverified) | cinevva 2026 guide |
| **Quaternius / Rigify** | CC0 animated low-poly packs; Blender's free rig generator | Free | Local; weak OK | Rigify scriptable via Blender Python/MCP | cinevva 2026; awesome-gamedev |

---

## 3. 2D art, pixel art, sprites, tilesets

| Tool | For | Cost | Local / PC | How Claude drives it | Where recommended |
|---|---|---|---|---|---|
| **Aseprite** — aseprite.org | Industry-standard pixel art + animation | One-time purchase (source-available; can be compiled free) | Local; weak OK | **CLI** (`aseprite -b` to export sheets, run Lua scripts); Lua API | alternativeto.net; 163.com 2026 pixel-editor comparison |
| **Pixelorama** — orama-interactive.itch.io/Pixelorama | Free pixel editor (built on Godot), tilemaps, browser version | Free, MIT | Local or browser; weak OK | Manual only | awesome-gamedev |
| **LibreSprite** — libresprite.github.io | Free fork of old Aseprite | Free, GPL | Local; weak OK | CLI (inherited, unverified) | alternativeto.net |
| **Krita** — krita.org | Painting, concept art, hand-drawn sprites | Free | Local; weak OK | Python scripting (manual for most users) | awesome-gamedev |
| **Tiled** — mapeditor.org | Tile maps, level layout; imports into Godot/Unity/Defold | Free (pay-what-you-want) | Local; weak OK | Maps are XML/JSON text, Claude can generate them; CLI export | awesome-gamedev |
| **PixelLab** — pixellab.ai | AI pixel art: characters, rotations, animations, tilesets | Paid subscription; API pay per use | Cloud; weak OK | **MCP** `pixellab-mcp` (npm, API key) + REST API | pixellab.ai/pixellab-api; cinevva "AI pixel art generators 2026" |
| **Retro Diffusion** — retrodiffusion.ai | AI pixel art with clean palettes; Aseprite extension | Pay per use, prepaid, no subscription; Aseprite extension is a one-time purchase (itch.io) | Cloud (extension runs locally, needs GPU) | **MCP** retro-diffusion-mcp (free cost estimates before spending) | mcpservers.org listing; astropulse.itch.io |
| **ChatGPT images (OpenAI)** — chatgpt.com | Concept sheets (front / side / back views for AI 3D), characters, items, UI mock-ups, icons, textures, key art | Free tier + paid plans (ChatGPT subscription); API pay per use | Cloud; weak OK | OpenAI Images API (key in env); through the Codex CLI with a ChatGPT plan; or Claude drives chatgpt.com in the user's browser (Claude in Chrome). Strong at following detailed prompts and keeping text legible | (widely used; see toolkit.md « Image generation ») |
| **Gemini images ("Nano Banana", Google)** — gemini.google.com | Same uses; especially editing an existing image by conversation, keeping one character consistent across several images, multi-image references | Free tier + paid plans (Google AI subscription); API pay per use | Cloud; weak OK | Gemini API (key in env); Google's Antigravity app; or Claude drives gemini.google.com in the user's browser. Good second opinion next to ChatGPT | (widely used; see toolkit.md « Image generation ») |
| **Other image models** (Midjourney, Flux, Scenario) | Style exploration (Midjourney), open-weights local generation (Flux), game-asset models trained on your style (Scenario) | Midjourney paid subscription; Flux free to self-host; Scenario free tier + paid plans | Cloud, or local for Flux (strong GPU) | Midjourney manual only; Flux via ComfyUI API; Scenario has an API | (widely used) |

AI art note: Steam asks you to disclose AI-generated content in the store page survey; keep a record of which assets are AI-made.

---

## 4. Sound effects, voice, music

| Tool | For | Cost | Local / PC | How Claude drives it | Licence notes / where recommended |
|---|---|---|---|---|---|
| **jsfxr / Bfxr / ChipTone / rFXGen** — sfxr.me, bfxr.net, sfbgames.itch.io/chiptone | Retro bleeps: jumps, coins, hits | Free | Browser or local; weak OK | jsfxr is open JS (Claude can generate parameter sets or code); others manual | You own the output. awesome-gamedev lists sfxr/jsfxr/rFXGen |
| **Freesound** — freesound.org | Huge community SFX library | Free (account) | Web | REST API (key) | Licence **per sound**: CC0, CC BY (credit), CC BY-NC (**no commercial**). Check each file. awesome-gamedev |
| **Sonniss GDC bundle** — sonniss.com/gameaudiogdc | Yearly free pro SFX pack (tens of GB) | Free | Download | Manual | Royalty-free, commercial OK (unverified for 2026 bundle) |
| **ElevenLabs** — elevenlabs.io | AI SFX from text, voices/dialogue, music | Free tier + paid plans (usage is metered in credits) | Cloud; weak OK | **Official MCP** (github.com/elevenlabs/elevenlabs-mcp) + REST API | Commercial use on paid plans; Eleven Music marketed as licensed for commercial use. elevenlabs.io/pricing; dev.to pricing 2026 |
| **Suno** — suno.com | AI songs/loops, instrumental game music | Free tier + paid plans; since 3 Sep 2026 commercial rights tied to monthly downloads (a capped number of downloads per month on each paid plan) per third-party trackers; free tier: no commercial use | Cloud; weak OK | **No official public API** (partner beta only); unofficial wrappers break ToS — manual use advised | Partly licensed (Warner deal); UMG/Sony litigation reported ongoing. musicbusinessworldwide.com; usagepricing.com |
| **Udio** — udio.com | AI music | In transition to a "fully licensed" platform in 2026 after label deals; download rules unclear (unverified) | Cloud | Manual only | Check terms before shipping. musicbusinessworldwide.com |
| **Royalty-free libraries**: Incompetech (Kevin MacLeod), Pixabay Music, Free Music Archive, OpenGameArt music | Ready tracks | Free | Web | Manual (Pixabay has an API for images; audio API unverified) | Incompetech = CC BY (credit required); FMA licences vary per track |
| **BeepBox / LMMS / Bosca Ceoil Blue** | Make your own chiptune / music for free | Free | Browser / local; weak OK | BeepBox songs are URL-encoded text (Claude could write them, unverified); others manual | awesome-gamedev |
| **Local TTS (Piper, Kokoro)** | Free offline placeholder voices | Free, open models | Local; weak OK (CPU) | Python/CLI | Check each model's licence (unverified) |

Rule of thumb: pure AI music may not be copyrightable, so you can use it but might not be able to stop others copying it. Keep receipts/plan proof from the month you generated each track.

---

## 5. Free and paid asset sources

| Source | What | Cost / licence | How Claude uses it | Where recommended |
|---|---|---|---|---|
| **Kenney** — kenney.nl | Thousands of consistent 2D/3D/UI/audio packs | Free, **CC0** (donations) | Downloads are plain zips; Claude can pick and import files | awesome-gamedev (Kenney icons) |
| **itch.io assets** — itch.io/game-assets | Huge indie marketplace, many free/pay-what-you-want | Per-pack licences | Manual purchase/download | widely cited (itch.io devlogs) |
| **OpenGameArt** — opengameart.org | Community 2D/3D/audio | Free; CC0 / CC BY / GPL mix | Manual; check licence per file | awesome-gamedev |
| **Poly Haven** — polyhaven.com | HDRIs, PBR textures, models | Free, CC0 | Public API; built into community "MCP for Blender" | community Blender MCP README |
| **Poly Pizza** — poly.pizza | Low-poly 3D models | Free (CC0 / CC BY) | API exists (unverified) | awesome-gamedev |
| **Fab (Epic) + Quixel Megascans** — fab.com | Marketplace; **all Megascans free again since Nov 2026** | Megascans free; Fab Standard License allows commercial use (also outside Unreal per Fab licence, unverified) | Manual / Fab plug-in in Unreal and Blender | cgchannel.com (Nov 2026); 80.lv |
| **Sketchfab** — sketchfab.com | Downloadable 3D models (many CC) | Free and paid; licence per model (now tied to Fab, unverified) | API; integrated in community Blender MCP | community Blender MCP README |
| **Unity Asset Store** | Unity-specific assets and tools | Paid/free | Manual | unity.com |

Always check: CC BY requires credits in your game; NC licences forbid selling the game.

---

## 6. Inspiration and reference

| Source | What | Cost | Notes / Claude |
|---|---|---|---|
| **Game UI Database** — gameuidatabase.com | 55,000+ UI screenshots + videos, filterable by screen type, genre, style | Free tier + paid plans (paid supporter tier) | Manual; reference only, not reusable art. creativebloq.com, gamedeveloper.com |
| **Interface In Game** — interfaceingame.com | Game UI screens and videos | Free | Manual (unverified current status) |
| **Lospec** — lospec.com | Pixel art palettes, tutorials | Free | Palettes downloadable as text/hex, Claude can apply them |
| **ArtStation / Pinterest / Dribbble / Behance** | Concept art, mood boards, UI styles | Free browsing | Manual; Claude can read public pages via browser tools |
| **MobyGames** — mobygames.com | Game database with screenshots, credits, platforms | Free; API on paid plans | Research comparable games |
| **GDC Vault** — gdcvault.com | Conference talks (design, postmortems) | Many free talks; full access is a paid subscription | Also on the GDC YouTube channel |
| **Subreddits** (r/gamedev, r/IndieDev, r/godot, r/unity3d, r/unrealengine, r/blender, r/gameassets, r/GameAudio, r/DestroyMyGame for blunt feedback, r/playmygame) | Peer advice, feedback, showcases | Free | Not readable by these research tools; the user reads/posts by hand |
| **Steam store + SteamDB / Gamalytic** | Study genres, tags, follower and review counts | Free / freemium | Public pages readable by Claude |

---

## 7. Playtesting, publishing, marketing

| Tool | For | Cost | How Claude helps | Where recommended |
|---|---|---|---|---|
| **Steam (Steamworks)** — partner.steamgames.com | Main PC store; Steam Playtest and demos | One-time fee per app (recouped after a revenue threshold) plus a revenue share on sales | Builds uploaded with SteamCMD/ContentBuilder (CLI, scriptable); store text drafting. Account setup, tax and bank forms = user only | Steamworks docs "appfee"; ziva.sh (Oct 2026) |
| **itch.io** — itch.io | Free hosting for jams, prototypes, early builds; web builds | Free; you choose the revenue share | **butler** CLI uploads builds (fully scriptable) | itch.io docs; awesome lists |
| **Steam Next Fest / demo** | Biggest free visibility event | Free | Plan dates, build checklist | howtomarketagame.com (Chris Zukowski) (unverified current) |
| **presskit() / Press Kitty / impress** | Press kit page | Free | Claude can write the HTML press kit itself | (unverified current status of presskit()) |
| **OBS Studio + DaVinci Resolve** | Capture gameplay, cut trailers | Free (Resolve Studio paid) | OBS has a websocket API; Resolve has Python scripting (Studio, unverified); ffmpeg CLI for cuts/GIFs | widely used |
| **Discord** | Community, playtester group | Free | Bots via API (needs user approval to post) | widely used |
| **Keymailer / Woovit** | Send keys to streamers/YouTubers | Free tier + paid plans | Manual | (unverified) |

Playtest loop for beginners: itch.io private page or Steam Playtest → small Discord → r/DestroyMyGame clip → Next Fest demo.

---

## 8. Version control and backup

| Tool | For | Cost | How Claude drives it | Notes |
|---|---|---|---|---|
| **Git + GitHub (+ GitHub Desktop)** — github.com | History, undo, cloud backup | Free tier + pay per use (LFS storage and bandwidth beyond the free quota) | **git CLI** — Claude does commits/branches natively; GitHub MCP / `gh` CLI | Use `.gitignore` for engine caches (`.godot/`, `Library/`); LFS for big art/audio. diversion.dev 2026 guide |
| **Anchorpoint** — anchorpoint.app | Git made simple for artists, file locking, big files | Free tier + paid plans (Personal free: non-commercial, 1 user; per-user Team plan) | Wraps Git, so Claude can still use git CLI | anchorpoint.app/policies/facts |
| **Diversion** — diversion.dev | Cloud VCS built for game binaries | Free tier for small teams (vendor claim, unverified limits) | CLI (unverified) | diversion.dev |
| **Unity Version Control (Plastic)** | Unity-integrated VCS | Free tier exists (limits unverified) | CLI `cm` | unity.com |
| **Plain backups** (zip + cloud drive, or OneDrive/Dropbox history) | Minimum safety net | Free–cheap | Claude can script a dated zip | Do this even with Git |

Beginner minimum: Git from day one (Claude handles it), plus one off-site copy. Never let two Claude sessions edit the same project folder without Git.

---

## Choice rules

### By PC power
- **No dedicated GPU (laptop, integrated graphics, 8 GB RAM)** → 2D or low-poly 3D in **Godot (Compatibility renderer)** or GameMaker/Defold. All AI generation in the **cloud** (Meshy/Tripo, PixelLab, ElevenLabs). Blender only for low-poly and simple renders. Avoid Unreal, local Hunyuan3D/TRELLIS, and Cycles-heavy rendering.
- **Mid (6–8 GB VRAM, 16 GB RAM)** → Godot Forward+ or Unity for 3D; Blender sculpting at moderate detail; local Hunyuan3D shape-only possible at low settings, but cloud is faster. Unreal works for small scenes only.
- **Strong (12–24 GB VRAM, 32 GB+ RAM)** → Unreal becomes realistic; local open 3D models (Hunyuan3D full texture ~20 GB, TRELLIS.2 16 GB+) via ComfyUI save per-model fees; local TTS/image models possible.

### By budget
- **Zero** → Godot + Blender + Krita/Pixelorama + Tiled + jsfxr + Freesound (CC0 only) + Kenney/Poly Haven/Megascans + Incompetech (with credits) + itch.io + Git/GitHub. AI: free tiers only (Meshy free, ElevenLabs free) — read the licence (Meshy free = CC BY, Suno free = no commercial use).
- **Small subscriptions** → pick by need, one at a time: Meshy Pro for 3D, *or* PixelLab/Retro Diffusion pay-per-use for pixel art; ElevenLabs Starter for SFX; Suno Pro or ElevenLabs music for tracks; Aseprite as a one-time purchase. Cancel between production phases. Budget the one-time Steam app fee.
- **Larger budget** → Meshy Studio or Rodin for hero assets, ElevenLabs Creator for voices, Suno Premier, Anchorpoint Team for a small team. Spend on a human artist/composer for key art and the trailer before buying more AI credits.

### By Claude plan (lighter vs heavier automation)
(Plan names and limits change; "Ultra" was named in the brief but not verified here.)
- **Pro** → Claude writes code and scripts; the user runs the editor and does art steps by hand. Prefer engines with text files (Godot) so each change is cheap; one MCP at a time (e.g. Godot MCP only). Avoid long batch jobs (mass asset generation, long test runs).
- **Max** → full loops: engine MCP + Blender MCP + Meshy/ElevenLabs MCP in the same session; headless test suites; parallel subagents for asset batches.
- **Highest tier / heaviest use** → long autonomous pipelines (generate → import → test → build) and several parallel sessions; still keep a human check on every art/audio choice and on anything that spends money or publishes.

### 2D vs 3D
- **2D pixel art** → Godot or GameMaker + Aseprite (CLI export Claude can run) + PixelLab/Retro Diffusion for drafts + Tiled + sfxr. Lowest PC and budget needs; best fit for beginners.
- **2D hand-drawn / HD** → Godot or Unity + Krita; AI image models for concepts only; consistency is the hard part, so lock a palette (Lospec) and a style sheet early.
- **3D low-poly / stylised** → Godot or Unity + Blender (MCP) + Kenney/Quaternius/Poly Pizza + Meshy/Tripo for props + Mixamo or Meshy auto-rig for characters.
- **3D realistic** → Unreal + Megascans (free) + Rodin/Meshy for hero props; needs a strong PC and much more time — not a first project.
- **"Weak PC + 3D"** → low-poly, Godot, AI 3D in the cloud (Meshy) rather than local sculpting; pre-render 3D to 2D sprites in Blender if real-time 3D is too slow.

### Always
- Check every asset's licence (CC BY → credits; NC → cannot sell) and keep a list of AI-made assets for Steam's disclosure.
- Git before the first line of code.
- Prototype with free tools; pay for a tool only when it removes a bottleneck you have actually hit.

---

## Sources consulted (Dec 2026)
- github.com/Calinou/awesome-gamedev
- unity.com/blog/unity-plugin-for-claude-code; unity.com/blog/unity-ai-mcp-how-to-get-started; strayspark.studio/blog/is-unity-mcp-free-2026
- dev.epicgames.com/documentation/en-us/unreal-engine/unreal-mcp-in-unreal-editor; Epic hardware specs page
- cdn.jsdelivr.net/gh/coding-solo/godot-mcp README; mcpservers.org Godot MCP listings
- blender.org/lab/mcp-server; claude.com/connectors/blender; strayspark.studio official Blender MCP comparison 2026
- docs.meshy.ai (pricing, remote MCP); github.com/meshy-dev/meshy-mcp-server
- 3daistudio.com AI 3D generator pricing compared (1 Nov 2026, vendor-run)
- docs.comfy.org Hunyuan3D and TRELLIS.2 tutorials
- app.cinevva.com free character animations & rigging (2026); AI pixel art generators (2026)
- pixellab.ai/pixellab-api; npm pixellab-mcp; mcpservers.org retro-diffusion-mcp
- github.com/elevenlabs/elevenlabs-mcp; elevenlabs.io/pricing; dev.to ElevenLabs pricing 2026
- musicbusinessworldwide.com (Suno/Udio licensing, Suno download limits); usagepricing.com Suno 2026-09-03
- gamingonlinux.com / pocketgamer.biz (GameMaker GMRT 2027)
- defold.com blog (H1 2026, 1.13.1)
- cgchannel.com (Megascans free, Nov 2026)
- partner.steamgames.com/doc/gettingstarted/appfee
- creativebloq.com / gamedeveloper.com (Game UI Database 2.0)
- docs.github.com Git LFS billing; anchorpoint.app/policies/facts; diversion.dev
