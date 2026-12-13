# Toolkit guide: creative projects (video, motion, music, art, 3D, organisation)

For Claude (Claude Code + MCP connectors, APIs, CLIs) to recommend tools to beginners on creative projects.
Researched 14 Dec 2026. Prices are USD and were "checked Dec 2026" through vendor pages and recent comparison
sites. Third-party price pages often disagree, so give the user the vendor link and say "check before buying".
Anything not confirmed is marked (unverified).

**Legend.** PC: `weak OK` = fine on a weak PC / laptop without a dedicated GPU · `mid` = recent CPU, 16 GB RAM,
some GPU helps · `strong GPU` = needs a strong GPU (4K editing, 3D rendering, local AI).
**Drive** = how Claude can control it: MCP (official / community), API, CLI, scripting, or manual only.
"Directory" = listed in the Claude connectors directory (claude.com/connectors).

---

## 1. Video editing

- **DaVinci Resolve** — https://www.blackmagicdesign.com/products/davinciresolve
  Full editor + colour + audio (Fairlight) + VFX (Fusion). Free (no watermark); Studio $295 one-time (unverified, long-standing price).
  Local; `strong GPU` for 4K/effects, `mid` for 1080p. Drive: built-in Python/Lua scripting API; community MCPs
  `resolve-mcp` (PyPI, ~215 tools, Studio scripting) and `samuelgursky/davinci-resolve-mcp`; `saadk408/davinci-resolve-lua-mcp` targets the free edition.
  Resolve must be open. Sources: most-cited free pick in 2026 roundups (https://buffer.com/library/video-editing-software/), https://github.com/samuelgursky/davinci-resolve-mcp
- **CapCut** — https://www.capcut.com
  Fast template/short-form editor (desktop, web, mobile), auto-captions. Free tier; Standard ~$9.99/mo (1080p cap), Pro ~$19.99/mo or $179.99/yr, varies by region.
  Cloud+local; `weak OK`. Drive: manual only. Caveat: April 2026 terms grant a broad licence over uploaded content
  (incl. voice/likeness), commentators flag it; avoid for client or sensitive work. Sources: https://www.capcut.com/help/how-much-does-capcut-pro-cost, https://podcastle.ai/blog/capcut-terms-of-service
- **Adobe Premiere Pro** — https://www.adobe.com/products/premiere.html
  Industry-standard NLE. $22.99/mo single app (annual, billed monthly); Creative Cloud Pro ~$70/mo (promos for new users).
  Local; `mid` to `strong GPU`. Drive: ExtendScript/UXP scripting (community bridges); the **Adobe for creativity** connector
  (directory) offers cloud Quick Cut, resize, render and Enhance Speech, not Premiere itself. Source: https://www.adobe.com/creativecloud/plans.html
- **Kdenlive** — https://kdenlive.org — Open-source multitrack editor (Win/Mac/Linux). Free. Local; `weak OK` with proxies.
  Drive: projects are MLT XML, so Claude can write/edit them and render with `melt` CLI (unverified for complex projects). Source: r/VideoEditing free-editor threads (unverified link).
- **Shotcut** — https://shotcut.org — Simple open-source editor. Free. Local; `weak OK`. Drive: also MLT XML + `melt`; else manual.
  Source: https://theguidex.com/best-video-editing-softwares/
- **Descript** — https://www.descript.com
  Edit video/podcast by editing the transcript; filler-word removal, Studio Sound, AI voice. Free (60 media min, 720p, watermark);
  Hobbyist $16/mo yr ($24 mo), Creator $24 yr ($35 mo), Business $50 yr. Cloud; `weak OK`. Drive: manual (an API exists for some import tasks, unverified).
  Source: https://www.castmagic.io/blog/descript-pricing
- **Clipchamp** — https://clipchamp.com — Browser editor built into Windows. Free 1080p; Premium ~$12/mo (unverified). `weak OK`. Manual only.

### Programmatic video (Claude writes the video)
- **FFmpeg** — https://ffmpeg.org — The universal cut/convert/caption/mix CLI. Free. Local; `weak OK` (GPU encode optional).
  Drive: CLI directly from Claude Code (best route); MCPs: Kinocut (ex mcp-video, Apache-2.0, local), `conneroisu/vfx-mcp`.
  Source: https://kyanitelabs.github.io/mcp-video/
- **Remotion** — https://www.remotion.dev — Videos written as React code: motion graphics, captions, data videos, explainers.
  Free for individuals and companies up to 3 people (commercial OK); Company licence from $25/seat/mo or $0.01/render (min $100/mo).
  Local (Node) or cloud render (Lambda); `mid`. Drive: pure code, Claude does everything; official Remotion agent skills exist
  (best-practices, captions, render). Source: https://www.remotion.dev/docs/license
- **MoviePy** — https://github.com/Zulko/moviepy — Python video editing over FFmpeg. Free (MIT). `weak OK`. Drive: Python scripts. Good for batch cuts, title cards.
- **Motion Canvas** — https://motioncanvas.io — TypeScript animation library for explainer animations. Free (MIT). `weak OK`. Drive: code. (Alternative: Manim for maths, https://www.manim.community)

### AI video generation (cloud, `weak OK`)
- **Sora** — discontinued: app closed 26 Apr 2026, API removed 24 Sep 2026. Do not recommend. https://www.nbcnews.com/tech/tech-news/openai-shuttering-sora-video-generating-service-rcna264989
- **Google Veo (Flow / Gemini app)** — https://labs.google/flow — Text/image-to-video with native audio. Google AI Pro ~$19.99/mo with monthly credits (unverified price);
  API per second (~$0.05 Lite silent to ~$0.40 Standard with audio). One source says Veo 3.1 Fast/Quality retire 5 Dec 2026 for Veo 3.1 Lite (unverified).
  Drive: Gemini API (REST). Source: https://support.google.com/googleone/answer/16287445
- **Kling** — https://kling.ai — Strong motion/value. From ~$8.80/mo; 5 s 1080p clip ≈ $0.80. Drive: official API (prepaid packages, kling.ai/dev/pricing), also via fal/Krea. Source: https://aibusinessweekly.net/p/kling-ai-pricing
- **Runway** — https://runwayml.com — Gen-4.5, editing tools. Free 125 one-time credits; Standard $15/mo ($12 yr), Pro $35, Max $95. Drive: official API. Source: https://reel-stack.com/compare/kling-vs-luma-dream-machine-vs-runway-vs-veo-3
- **Luma Dream Machine** — https://lumalabs.ai — No free plan; Plus $30/mo ($25 yr). Drive: API. Source: same as above.
- Note: AI clips need disclosure on YouTube/TikTok when realistic; never real people without consent.

### Subtitles and clipping
- **OpusClip** — https://www.opus.pro — Long video → viral-style shorts with captions. Free tier; Starter $15/mo, Pro $29/mo. Cloud. Drive: API on business tiers (unverified); else manual. Source: https://www.castmagic.io/blog/opus-clip-pricing
- **Whisper / faster-whisper** — https://github.com/SYSTRAN/faster-whisper — Local transcription → SRT. Free. `weak OK` (CPU slow, GPU fast). Drive: Python/CLI; burn in with FFmpeg. The zero-cost subtitle route.

## 2. Motion design and animation

- **Adobe After Effects** — https://www.adobe.com/products/aftereffects.html — Standard for motion graphics/compositing. $22.99/mo or in CC Pro. Local; `mid`–`strong GPU`.
  Drive: ExtendScript; community MCPs `a-y-ibrahim/after-effects-mcp` (47 tools, MIT), `kumoproductions/mcp-aftereffects` (no plugin). Source: https://www.provideocoalition.com/is-cavalry-the-after-effects-killer/
- **Cavalry** — https://cavalry.scenegroup.co — Procedural 2D motion (now part of Canva). Free version covers much 2D work; Pro paid (price unverified). Local; `mid`.
  Drive: JavaScript scripting inside the app; no known MCP. Source: https://photography.tutsplus.com/is-cavalry-the-end-of-after-effects--ytc-101c, https://schoolofmotion.com/blog/getting-started-with-cavalry-5-things-every-beginner-should-know
- **Blender** (2D Grease Pencil + 3D) — see §5.
- **Rive** — https://rive.app — Interactive/state-machine animations for apps, web, games. Free (export splash); Cadet $9/seat/mo. Cloud editor; `weak OK`.
  Drive: manual editor; runtimes are code. Source: https://rive.app/blog/rive-s-new-9-mo-plan
- **Lottie** — https://airbnb.io/lottie — JSON vector animation format (exported from AE via Bodymovin, or LottieFiles). Free format; LottieFiles has paid plans.
  Drive: JSON is text, Claude can generate/edit simple Lottie files directly. `weak OK`.
- **Jitter** — https://jitter.video — Browser motion design for UI/social, Figma import. Free (watermark, resolution limits); Pro ~$15/user/mo. `weak OK`. Manual only. Source: https://toolradar.com/compare/rive-vs-jitter
- **Figma (Motion)** — https://www.figma.com — UI design with motion; official Figma MCP in directory. Free Starter. `weak OK`.

## 3. Music and audio

### DAWs (all local)
- **REAPER** — https://www.reaper.fm — Light, deep, scriptable DAW; Reddit favourite for value. $60 personal licence; 60-day trial not enforced.
  `weak OK`. Drive: Lua/EEL/Python ReaScript; community MCPs `xDarkzx/Reaper-MCP` (173 tools), `itsuzef/reaper-mcp` (60 tools). Source: https://gummysearch.com/tools/best-products/music-production-software/
- **Ableton Live 12** — https://www.ableton.com/shop/live/ — Electronic/live production. Intro $99, Standard $349, Suite $749 (Live 13 announced for early 2027; upgrade offer). `mid`.
  Drive: community `ahujasid/ableton-mcp` (MIDI Remote Script), `ableton-mcp-server` via AbletonOSC. Source: https://github.com/ahujasid/ableton-mcp
- **FL Studio** — https://www.image-line.com — Beatmaking, lifetime free updates. Producer ~$179 (Fruity cheaper). `mid`. Drive: manual (MIDI scripting API in Python exists, limited). Source: https://musicsoftwaredeals.com/price-history/image-line-fl-studio-producer-edition-by-image-line-software/
- **GarageBand** — https://www.apple.com/mac/garageband/ — Free on Mac/iOS; best beginner start on Apple. `weak OK`. Manual only. Source: https://musicradar.com/news/best-beginner-daws
- **LMMS** — https://lmms.io — Free open-source pattern DAW (Win/Mac/Linux). `weak OK`. Manual; project files are XML (scriptable, unverified).
- **Free Windows alternatives**: Cakewalk Sonar free tier, Waveform Free, Reason Free (Aug 2026). Source: https://weraveyou.com/2026/09/best-free-daw-music-production-2026/

### AI music (cloud) — licensing first
- **Suno** — https://suno.com — Songs from prompts/lyrics. Free (no commercial use); Pro ~$10/mo, Premier ~$30/mo (unverified exact). Paid subscribers keep commercial rights for songs made while subscribed.
  Warner settled (Nov 2025); licensed models replacing old ones in 2026; UMG/Sony disputes continue. AI-only music may not be copyrightable; distributors may refuse it.
  Drive: no official public API (unverified); manual. Source: https://pract.is/blog/ai-music-2026-suno-udio-copyright-licensing-guide
- **Udio** — https://www.udio.com — Settled with UMG/Warner/Kobalt; downloads disabled since Oct 2025, licensed "walled garden" platform pending. Not usable for exporting tracks now. Source: https://routenote.com/blog/udio-stops-user-downloads-after-umg-deal-heres-why/
- **ElevenLabs Music + SFX** — https://elevenlabs.io — Music trained on licensed data and sound effects; the safer pick for commercial video beds. In ElevenLabs plans (below).
- **Stock music** (safest for YouTube Content ID): YouTube Audio Library (free), Pixabay Music (free), Epidemic Sound / Artlist (paid, prices unverified).

### Voice
- **ElevenLabs** — https://elevenlabs.io — TTS, voice cloning, dubbing, SFX, music. Free; Starter $6/mo; Creator $22/mo (121k credits, pro voice clone).
  Drive: REST API + official MCP (hosted at api.elevenlabs.io/v1/mcp, OAuth; old local server deprecated). Source: https://github.com/elevenlabs/elevenlabs-mcp
- **Local TTS** (Piper, Kokoro, unverified quality ranking) — free, `weak OK`–`mid`, Python CLI. For zero budget.

### Audio cleanup
- **Adobe Podcast Enhance Speech** — https://podcast.adobe.com/enhance — One-click voice repair. Free tier with limits (limit unverified); Premium in Adobe plans.
  Drive: Adobe for creativity connector has `media_enhance_speech` (directory). Source: connector tool list (observed).
- **Auphonic** — https://auphonic.com — Levelling, loudness, noise reduction, podcast publishing. Free 2 h/mo; S ~$13/mo (9 h). Drive: REST API + CLI-friendly. Source: https://auphonic.com/pricing
- **Audacity** — https://www.audacityteam.org — Free audio editor. `weak OK`. Drive: mod-script-pipe scripting (Python). 
- **FFmpeg loudnorm / RNNoise filters** — free, scripted cleanup for batches.

### Podcast hosting
- **Spotify for Creators** — https://creators.spotify.com — Free, no paid plan. Manual. Source: https://transistor.fm/best-podcast-hosting-platform/
- **RSS.com** — https://rss.com — Free plan, paid ~$15/mo yr; auto-distribution. Manual (API unverified).
- **Buzzsprout** — https://www.buzzsprout.com — Beginner-friendly, free trial, paid by upload hours up to $79/mo. API available (unverified scope). Source: https://www.g2.com/compare/buzzsprout-vs-rss-com
- **Transistor** — https://transistor.fm — Multi-show, from ~$19/mo (unverified); REST API.

## 4. Illustration and visual art

- **Krita** — https://krita.org — Free open-source painting (Win/Mac/Linux). `weak OK`. Drive: Python scripting API (plugins); no known MCP. Source: r/DigitalArt free-software threads (unverified link).
- **Procreate** — https://procreate.com — iPad painting, $12.99 one-time; Procreate Dreams (animation) $19.99. iPad only. Manual. Source: https://toolradar.com/compare/procreate-vs-clip-studio-paint
- **Clip Studio Paint** — https://www.clipstudio.net — Comics/manga/illustration/animation. Pro $49.99 one-time, EX $219, or ~$4.99/mo. `weak OK`. Manual. Source: https://toolradar.com/tools/clip-studio-paint/pricing
- **Affinity (by Canva)** — https://www.affinity.studio — Photo + vector + layout in one app, **free since Oct 2025** (Canva account needed); AI tools need Canva Pro. `weak OK`. Manual (unverified scripting). Source: https://www.techradar.com/pro/affinity-by-canva-2026-review
- **Adobe Photoshop / Illustrator** — https://www.adobe.com — $22.99/mo each or CC Pro. `mid`. Drive: UXP/ExtendScript; Adobe for creativity connector does cloud edits (remove background, fill, expand, vectorize). Source: https://www.adobe.com/creativecloud/plans.html
- **GIMP / Inkscape** — https://www.gimp.org, https://inkscape.org — Free. Inkscape SVG is plain text: Claude can write SVG art directly and Inkscape CLI exports it.

### AI images (cloud) — licensing caveats
- **Midjourney** — https://www.midjourney.com — Most "artistic" look. $10 / $30 / $60 / $120 per month; paid plans include commercial rights; companies over $1M revenue need Pro+; stealth (private) mode from Pro $60.
  Drive: no official public API; manual (web). Source: https://www.eesel.ai/en/blog/midjourney-pricing
- **Nano Banana (Gemini image)** — https://gemini.google.com — Best text-in-image, consistency, conversational edits. Free in Gemini app with limits; API ~$0.067 (NB2, 1K) to ~$0.134–0.24 (Pro). SynthID watermark.
  Drive: Gemini API. Source: https://invideo.io/blog/ai-image-model-pricing/
- **GPT Image (OpenAI)** — https://platform.openai.com — In ChatGPT plans; API ~$0.006–0.03+ per image by quality. Drive: OpenAI API. Source: same.
- **FLUX.2 (Black Forest Labs)** — https://bfl.ai — Photoreal; API ~$0.03/MP (pro), ~$0.015 (klein); open-weight variants run locally on a `strong GPU` (ComfyUI). Check the licence of each variant (some non-commercial). Source: same.
- **Ideogram** — https://ideogram.ai — Typography/posters/logos. Free tier; API ~$0.03–0.06/image. Drive: API. Source: https://www.wireflow.ai/blog/ideogram-api-pricing
- **Adobe Firefly** — https://firefly.adobe.com — Trained on licensed/Adobe Stock content; most "commercially safe" pitch. In Adobe plans. Drive: Adobe connector / Firefly API.
- **Caveats for all**: pure AI images may not be copyrightable (US Copyright Office stance); never prompt living artists' names or trademarked characters for commercial work; disclose AI use where the platform asks.

## 5. 3D renders and explainers

- **Blender** — https://www.blender.org — Free open-source 3D: modelling, animation, Grease Pencil 2D, Cycles/EEVEE rendering, video sequencer.
  Local; `mid` for EEVEE, `strong GPU` for Cycles at quality (CPU works, slow). Drive: **best-scripted creative app**: full Python API (`bpy`), headless `blender -b -P script.py` renders;
  **official Blender Lab MCP** (Blender 5.1+, in the Claude directory since Apr 2026, aimed at scripting/inspection); community "MCP for Blender" (`ahujasid/mcp-for-blender`, scene building + assets).
  Sources: https://claude.com/connectors/blender, https://mcpplaygroundonline.com/blog/blender-mcp-server, r/blender.
- **Spline** — https://spline.design — Browser 3D for web scenes, interactive hero graphics. Free tier; Hobby ~$12–15/seat, Pro ~$25–30 (conflicting sources). `weak OK`.
  Drive: **official hosted MCP** at mcp.spline.design/mcp (OAuth, call limits per plan). Source: https://docs.spline.design/generate/spline-mcp-server
- **Meshy / Tripo** — https://www.meshy.ai — Image/text → 3D model for props. Freemium; Meshy Pro ~$20/mo (unverified). Drive: REST API. Use for static assets, then render in Blender.
- **Three.js / React Three Fiber** — https://threejs.org — 3D in the browser, rendered to video via Remotion (`@remotion/three`). Free. Code only.

## 6. Inspiration (all free to browse)

- **Pinterest** (https://www.pinterest.com) — moodboards; Claude can't log in for you, but can propose search terms.
- **Behance** (https://www.behance.net) — full case studies (branding, illustration, motion).
- **Dribbble** (https://dribbble.com/tags/motion) — UI and motion shots.
- **ArtStation** (https://www.artstation.com) — concept art, 3D, game art.
- **Motionographer** (https://motionographer.com) — curated motion design work and studios.
- **Vimeo Staff Picks** (https://vimeo.com/channels/staffpicks) — short films, animation, music videos.
- **The Rookies** (https://www.therookies.co) — student/early-career 3D, VFX, animation.
- **YouTube channels for the craft** (well known, unverified as "current best"): Blender Guru, CG Cookie, Ben Marriott (After Effects), School of Motion, Jake Fellman, Every Frame a Painting (editing theory), In Depth Cine (cinematography), Andrew Huang, Bring Your Own Laptop (music), Proko (drawing).
- **Subreddits**: r/NewTubers, r/VideoEditing, r/editors, r/motiondesign, r/AfterEffects, r/blender, r/WeAreTheMusicMakers, r/podcasting, r/DigitalArt, r/ContentCreators, r/animation, r/learnart.

## 7. Publishing, scheduling, thumbnails

- **YouTube Studio** — https://studio.youtube.com — Upload, schedule, analytics. Free. Drive: YouTube Data API v3 (upload, metadata, playlists; OAuth; default quota 10,000 units/day, an upload costs a lot of it); community YouTube MCPs exist (quality varies). Uploading/publishing needs the user's explicit OK each time.
- **Buffer** — https://buffer.com — Schedule to YouTube Shorts, TikTok, Instagram, etc. Free (3 channels, 10 queued posts); Essentials ~$5–6/channel/mo, Team ~$10–12.
  Drive: developer API + hosted MCP (requests capped by plan). Source: https://buffer.com/pricing
- **Later** — https://later.com — Visual Instagram/TikTok planner. Starter $18.75/mo, Growth $37.50, Scale $82.50. Manual (API unverified). Source: https://toolradar.com/compare/buffer-mcp-vs-later
- **Postiz** — https://postiz.com — Open-source scheduler, self-host free or cloud paid (price unverified). API/CLI.
- **Canva** — https://www.canva.com — Thumbnails, social graphics, simple video. Free; Pro ~$120/yr. Drive: **official Canva connector** (directory): create/edit/resize/export designs. Source: https://www.canva.com
- **Thumbnails without Canva**: Photopea (free browser PSD editor), Affinity, or Claude-generated HTML/SVG rendered to PNG; AI images from §4 for backgrounds.

## 8. Project organisation (any project)

- **Notion** — https://www.notion.so — Docs + databases (content calendar, script library). Free; Plus ~$10/member/mo yr. Drive: **official MCP** (mcp.notion.com, directory).
- **Obsidian** — https://obsidian.md — Local Markdown notes, private, offline. Free; Sync ~$4/mo yr. Drive: vault is plain Markdown files, Claude Code edits it directly; community MCPs too. `weak OK`. Source: https://www.eesel.ai/blog/obsidian-pricing
- **Trello** — https://trello.com — Kanban boards for production stages. Free; Standard ~$5/user/mo (unverified). Drive: official connector in directory. Source: https://claude.com/marketplace/connectors/trello
- **Miro** — https://miro.com — Whiteboard for storyboards, moodboards, mind maps. Free (3 boards); Starter ~$8/mo yr (unverified). Drive: official Miro MCP (directory).
- **Google Drive/Sheets/Calendar** — free; official connectors; good for asset folders and a posting calendar.
- **A plain project folder + Markdown** — free; Claude Code's native habitat (scripts, briefs, shot lists, render logs).

---

## Choice rules

### By PC power
- **No GPU / weak laptop** → edit in CapCut, Clipchamp, Descript (cloud) or Shotcut/Kdenlive with proxies at 1080p; do heavy lifting in the cloud (AI video, ElevenLabs, Auphonic, Canva, Spline);
  code-driven video with FFmpeg + Remotion still works (renders are just slower). Music: REAPER, LMMS, GarageBand. Art: Krita, Affinity. 3D: Spline; Blender only for simple EEVEE scenes or overnight CPU renders.
- **Mid PC (16 GB RAM, entry/mid GPU)** → DaVinci Resolve free at 1080p (4K with proxies/optimized media), Blender EEVEE + light Cycles, Cavalry, Ableton/FL, local Whisper.
- **Strong GPU (RTX 4070+ / Apple M-Pro/Max)** → Resolve 4K + Fusion, Blender Cycles, After Effects, local AI (FLUX open weights in ComfyUI, local TTS), Studio-level work.

### By budget
- **Zero** → Resolve (or Kdenlive/Shotcut) · FFmpeg + Whisper + Remotion (individual licence) · Blender · Krita/Affinity/Inkscape · REAPER trial→licence later, LMMS, GarageBand, Audacity · Auphonic free 2 h · Spotify for Creators · YouTube Studio + Buffer free · Notion/Obsidian/Trello free. Avoid free-tier Suno for anything commercial.
- **Small (~$10–40/mo or one-time <$100)** → pick ONE paid lever for the bottleneck: ElevenLabs Starter/Creator (voice), Canva Pro (thumbnails), Descript Hobbyist (talking-head editing), Kling or Runway Standard (a few AI shots), REAPER $60, Procreate $12.99, Clip Studio Pro $49.99, Midjourney Basic/Standard, Suno Pro if releasing AI songs (check terms).
- **More (>$50/mo)** → Adobe CC Pro (Premiere + AE + Photoshop + Firefly), Resolve Studio, Ableton Suite, Midjourney Pro (stealth), higher AI-video tiers, OpusClip Pro for volume shorts, Buffer Team.

### By Claude plan (how much automation to propose)
Claude plans named Pro / Max are confirmed; an "Ultra" tier is (unverified) — treat it as "more than Max".
- **Pro (lighter usage limits)** → Claude as planner + script writer + "one command at a time" operator: write scripts/shot lists, run single FFmpeg commands, generate captions with Whisper,
  fill Notion/Trello, make Canva designs via connector, one ElevenLabs voice-over. The human edits manually in Resolve/CapCut. Avoid long Remotion builds or Blender scene-building loops that burn many turns.
- **Max** → code-driven pipelines become realistic: full Remotion explainer videos, Blender Python scenes rendered headless, FFmpeg batch pipelines (clip → caption → resize for 3 platforms),
  Resolve/REAPER/AE driven through community MCPs, iterative AI image/video prompting through APIs, subagents in parallel (one on voice, one on visuals).
- **Above Max (if available)** → long autonomous runs: weekly series produced end-to-end (script → voice → Remotion/Blender → captions → scheduled draft in Buffer/YouTube as *unlisted/draft*), multi-video batches, heavy Blender scene work. Publishing still needs the user's explicit OK per post.

### Other if-then rules
- If the user wants **shorts from long videos** → OpusClip (easy, paid) or Whisper + FFmpeg + Remotion captions (free, Claude-driven).
- If **talking-head / podcast** → Descript (edit by text) or Auphonic/Enhance Speech + Resolve.
- If **explainer / data / motion graphics and the user won't edit by hand** → Remotion (2D) or Blender Python (3D); both are Claude's strongest territory.
- If **music for a monetized channel** → stock library or ElevenLabs Music on a paid plan before Suno; never Udio exports (disabled); never trending copyrighted songs.
- If **the user needs it to be "theirs" legally** → human-made assets or Adobe Firefly/licensed stock; flag that pure AI output may not be copyrightable.
- If an app has **no MCP or API** (CapCut, Procreate, Midjourney, Jitter) → Claude prepares inputs (scripts, prompts, SRT, asset folders) and gives click-by-click steps; don't promise automation.
- If a **community MCP** is proposed → say it is third-party, check recent commits, keep the app's project backed up before letting Claude edit it.
