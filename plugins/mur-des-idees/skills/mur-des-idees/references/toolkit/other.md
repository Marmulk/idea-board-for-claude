# Toolkit guide: creative projects (video, motion, music, art, 3D, organisation)

For Claude (Claude Code + MCP connectors, APIs, CLIs) to recommend tools to beginners on creative projects.
Researched 14 Dec 2026 through vendor pages and recent comparison sites.
Prices are not listed: check the vendor's live pricing page when the user asks.
Anything not confirmed is marked (unverified).

**Legend.** PC: `weak OK` = fine on a weak PC / laptop without a dedicated GPU · `mid` = recent CPU, 16 GB RAM,
some GPU helps · `strong GPU` = needs a strong GPU (4K editing, 3D rendering, local AI).
**Drive** = how Claude can control it: MCP (official / community), API, CLI, scripting, or manual only.
"Directory" = listed in the Claude connectors directory (claude.com/connectors).

---

## 1. Video editing

- **DaVinci Resolve** — https://www.blackmagicdesign.com/products/davinciresolve
  Full editor + colour + audio (Fairlight) + VFX (Fusion). Cost: Free (no watermark); the Studio edition is a one-time purchase.
  Local; `strong GPU` for 4K/effects, `mid` for 1080p. Drive: built-in Python/Lua scripting API; community MCPs
  `resolve-mcp` (PyPI, ~215 tools, Studio scripting) and `samuelgursky/davinci-resolve-mcp`; `saadk408/davinci-resolve-lua-mcp` targets the free edition.
  Resolve must be open. Sources: most-cited free pick in 2026 roundups (https://buffer.com/library/video-editing-software/), https://github.com/samuelgursky/davinci-resolve-mcp
- **CapCut** — https://www.capcut.com
  Fast template/short-form editor (desktop, web, mobile), auto-captions. Cost: Free tier + paid plans (Standard has a 1080p cap, Pro), varies by region.
  Cloud+local; `weak OK`. Drive: manual only. Caveat: April 2026 terms grant a broad licence over uploaded content
  (incl. voice/likeness), commentators flag it; avoid for client or sensitive work. Sources: https://www.capcut.com/help/how-much-does-capcut-pro-cost, https://podcastle.ai/blog/capcut-terms-of-service
- **Adobe Premiere Pro** — https://www.adobe.com/products/premiere.html
  Industry-standard NLE. Cost: Paid subscription (single app or Creative Cloud Pro; promos for new users).
  Local; `mid` to `strong GPU`. Drive: ExtendScript/UXP scripting (community bridges); the **Adobe for creativity** connector
  (directory) offers cloud Quick Cut, resize, render and Enhance Speech, not Premiere itself. Source: https://www.adobe.com/creativecloud/plans.html
- **Kdenlive** — https://kdenlive.org — Open-source multitrack editor (Win/Mac/Linux). Cost: Free (open source). Local; `weak OK` with proxies.
  Drive: projects are MLT XML, so Claude can write/edit them and render with `melt` CLI (unverified for complex projects). Source: r/VideoEditing free-editor threads (unverified link).
- **Shotcut** — https://shotcut.org — Simple open-source editor. Cost: Free (open source). Local; `weak OK`. Drive: also MLT XML + `melt`; else manual.
  Source: https://theguidex.com/best-video-editing-softwares/
- **Descript** — https://www.descript.com
  Edit video/podcast by editing the transcript; filler-word removal, Studio Sound, AI voice. Cost: Free tier + paid plans (free tier: 60 media min, 720p, watermark;
  paid plans: Hobbyist, Creator, Business). Cloud; `weak OK`. Drive: manual (an API exists for some import tasks, unverified).
  Source: https://www.castmagic.io/blog/descript-pricing
- **Clipchamp** — https://clipchamp.com — Browser editor built into Windows. Cost: Free tier (1080p) + paid plans (Premium). `weak OK`. Manual only.

### Programmatic video (Claude writes the video)
- **FFmpeg** — https://ffmpeg.org — The universal cut/convert/caption/mix CLI. Cost: Free (open source). Local; `weak OK` (GPU encode optional).
  Drive: CLI directly from Claude Code (best route); MCPs: Kinocut (ex mcp-video, Apache-2.0, local), `conneroisu/vfx-mcp`.
  Source: https://kyanitelabs.github.io/mcp-video/
- **Remotion** — https://www.remotion.dev — Videos written as React code: motion graphics, captions, data videos, explainers.
  Cost: Free for individuals and small companies (up to 3 people, commercial OK); larger companies need a paid Company licence (subscription or pay per render).
  Local (Node) or cloud render (Lambda); `mid`. Drive: pure code, Claude does everything; official Remotion agent skills exist
  (best-practices, captions, render). Source: https://www.remotion.dev/docs/license
- **MoviePy** — https://github.com/Zulko/moviepy — Python video editing over FFmpeg. Free (MIT). `weak OK`. Drive: Python scripts. Good for batch cuts, title cards.
- **Motion Canvas** — https://motioncanvas.io — TypeScript animation library for explainer animations. Free (MIT). `weak OK`. Drive: code. (Alternative: Manim for maths, https://www.manim.community)

### AI video generation (cloud, `weak OK`)
- **Sora** — discontinued: app closed 26 Apr 2026, API removed 24 Sep 2026. Do not recommend. https://www.nbcnews.com/tech/tech-news/openai-shuttering-sora-video-generating-service-rcna264989
- **Google Veo (Flow / Gemini app)** — https://labs.google/flow — Text/image-to-video with native audio. Cost: Paid subscription (Google AI Pro) with monthly credits;
  API is pay per use (cheaper silent Lite tier, pricier Standard tier with audio). One source says Veo 3.1 Fast/Quality retire 5 Dec 2026 for Veo 3.1 Lite (unverified).
  Drive: Gemini API (REST). Source: https://support.google.com/googleone/answer/16287445
- **Kling** — https://kling.ai — Strong motion/value. Cost: Free tier + paid plans, pay per use through the API. Drive: official API (prepaid packages, kling.ai/dev/pricing), also via fal/Krea. Source: https://aibusinessweekly.net/p/kling-ai-pricing
- **Runway** — https://runwayml.com — Gen-4.5, editing tools. Cost: Free tier (125 one-time credits) + paid plans (Standard, Pro, Max). Drive: official API. Source: https://reel-stack.com/compare/kling-vs-luma-dream-machine-vs-runway-vs-veo-3
- **Luma Dream Machine** — https://lumalabs.ai — Cost: Paid subscription (Plus), no free plan. Drive: API. Source: same as above.
- Note: AI clips need disclosure on YouTube/TikTok when realistic; never real people without consent.

### Subtitles and clipping
- **OpusClip** — https://www.opus.pro — Long video → viral-style shorts with captions. Cost: Free tier + paid plans (Starter, Pro). Cloud. Drive: API on business tiers (unverified); else manual. Source: https://www.castmagic.io/blog/opus-clip-pricing
- **Whisper / faster-whisper** — https://github.com/SYSTRAN/faster-whisper — Local transcription → SRT. Free (open source). `weak OK` (CPU slow, GPU fast). Drive: Python/CLI; burn in with FFmpeg. The zero-cost subtitle route.

## 2. Motion design and animation

- **Adobe After Effects** — https://www.adobe.com/products/aftereffects.html — Standard for motion graphics/compositing. Cost: Paid subscription (or in CC Pro). Local; `mid`–`strong GPU`.
  Drive: ExtendScript; community MCPs `a-y-ibrahim/after-effects-mcp` (47 tools, MIT), `kumoproductions/mcp-aftereffects` (no plugin). Source: https://www.provideocoalition.com/is-cavalry-the-after-effects-killer/
- **Cavalry** — https://cavalry.scenegroup.co — Procedural 2D motion (now part of Canva). Cost: Free tier + paid plans (free version covers much 2D work; Pro is paid). Local; `mid`.
  Drive: JavaScript scripting inside the app; no known MCP. Source: https://photography.tutsplus.com/is-cavalry-the-end-of-after-effects--ytc-101c, https://schoolofmotion.com/blog/getting-started-with-cavalry-5-things-every-beginner-should-know
- **Blender** (2D Grease Pencil + 3D) — see §5.
- **Rive** — https://rive.app — Interactive/state-machine animations for apps, web, games. Cost: Free tier + paid plans (free exports carry a splash; Cadet is per seat). Cloud editor; `weak OK`.
  Drive: manual editor; runtimes are code. Source: https://rive.app/blog/rive-s-new-9-mo-plan
- **Lottie** — https://airbnb.io/lottie — JSON vector animation format (exported from AE via Bodymovin, or LottieFiles). Free format; LottieFiles has paid plans.
  Drive: JSON is text, Claude can generate/edit simple Lottie files directly. `weak OK`.
- **Jitter** — https://jitter.video — Browser motion design for UI/social, Figma import. Cost: Free tier (watermark, resolution limits) + paid plans (Pro, per user). `weak OK`. Manual only. Source: https://toolradar.com/compare/rive-vs-jitter
- **Figma (Motion)** — https://www.figma.com — UI design with motion; official Figma MCP in directory. Free Starter. `weak OK`.

## 3. Music and audio

### DAWs (all local)
- **REAPER** — https://www.reaper.fm — Light, deep, scriptable DAW; Reddit favourite for value. Cost: One-time purchase (personal licence); 60-day trial not enforced.
  `weak OK`. Drive: Lua/EEL/Python ReaScript; community MCPs `xDarkzx/Reaper-MCP` (173 tools), `itsuzef/reaper-mcp` (60 tools). Source: https://gummysearch.com/tools/best-products/music-production-software/
- **Ableton Live 12** — https://www.ableton.com/shop/live/ — Electronic/live production. Cost: One-time purchase (Intro, Standard, Suite editions; Live 13 announced for early 2027; upgrade offer). `mid`.
  Drive: community `ahujasid/ableton-mcp` (MIDI Remote Script), `ableton-mcp-server` via AbletonOSC. Source: https://github.com/ahujasid/ableton-mcp
- **FL Studio** — https://www.image-line.com — Beatmaking, lifetime free updates. Cost: One-time purchase (several editions). `mid`. Drive: manual (MIDI scripting API in Python exists, limited). Source: https://musicsoftwaredeals.com/price-history/image-line-fl-studio-producer-edition-by-image-line-software/
- **GarageBand** — https://www.apple.com/mac/garageband/ — Free on Mac/iOS; best beginner start on Apple. `weak OK`. Manual only. Source: https://musicradar.com/news/best-beginner-daws
- **LMMS** — https://lmms.io — Free open-source pattern DAW (Win/Mac/Linux). `weak OK`. Manual; project files are XML (scriptable, unverified).
- **Free Windows alternatives**: Cakewalk Sonar free tier, Waveform Free, Reason Free (Aug 2026). Source: https://weraveyou.com/2026/09/best-free-daw-music-production-2026/

### AI music (cloud) — licensing first
- **Suno** — https://suno.com — Songs from prompts/lyrics. Cost: Free tier (no commercial use) + paid plans (Pro, Premier). Paid subscribers keep commercial rights for songs made while subscribed.
  Warner settled (Nov 2025); licensed models replacing old ones in 2026; UMG/Sony disputes continue. AI-only music may not be copyrightable; distributors may refuse it.
  Drive: no official public API (unverified); manual. Source: https://pract.is/blog/ai-music-2026-suno-udio-copyright-licensing-guide
- **Udio** — https://www.udio.com — Settled with UMG/Warner/Kobalt; downloads disabled since Oct 2025, licensed "walled garden" platform pending. Not usable for exporting tracks now. Source: https://routenote.com/blog/udio-stops-user-downloads-after-umg-deal-heres-why/
- **ElevenLabs Music + SFX** — https://elevenlabs.io — Music trained on licensed data and sound effects; the safer pick for commercial video beds. In ElevenLabs plans (below).
- **Stock music** (safest for YouTube Content ID): YouTube Audio Library (free), Pixabay Music (free), Epidemic Sound / Artlist (paid subscription).

### Voice
- **ElevenLabs** — https://elevenlabs.io — TTS, voice cloning, dubbing, SFX, music. Cost: Free tier + paid plans (Starter; Creator with 121k credits and pro voice clone).
  Drive: REST API + official MCP (hosted at api.elevenlabs.io/v1/mcp, OAuth; old local server deprecated). Source: https://github.com/elevenlabs/elevenlabs-mcp
- **Local TTS** (Piper, Kokoro, unverified quality ranking) — free, `weak OK`–`mid`, Python CLI. For zero budget.

### Audio cleanup
- **Adobe Podcast Enhance Speech** — https://podcast.adobe.com/enhance — One-click voice repair. Free tier with limits (limit unverified); Premium in Adobe plans.
  Drive: Adobe for creativity connector has `media_enhance_speech` (directory). Source: connector tool list (observed).
- **Auphonic** — https://auphonic.com — Levelling, loudness, noise reduction, podcast publishing. Cost: Free tier (2 h of audio monthly) + paid plans (S tier, 9 h monthly). Drive: REST API + CLI-friendly. Source: https://auphonic.com/pricing
- **Audacity** — https://www.audacityteam.org — Free audio editor. `weak OK`. Drive: mod-script-pipe scripting (Python). 
- **FFmpeg loudnorm / RNNoise filters** — free, scripted cleanup for batches.

### Podcast hosting
- **Spotify for Creators** — https://creators.spotify.com — Free, no paid plan. Manual. Source: https://transistor.fm/best-podcast-hosting-platform/
- **RSS.com** — https://rss.com — Cost: Free tier + paid plans; auto-distribution. Manual (API unverified).
- **Buzzsprout** — https://www.buzzsprout.com — Beginner-friendly, free trial, paid plans by upload hours. API available (unverified scope). Source: https://www.g2.com/compare/buzzsprout-vs-rss-com
- **Transistor** — https://transistor.fm — Multi-show; Cost: Paid subscription; REST API.

## 4. Illustration and visual art

- **Krita** — https://krita.org — Free open-source painting (Win/Mac/Linux). `weak OK`. Drive: Python scripting API (plugins); no known MCP. Source: r/DigitalArt free-software threads (unverified link).
- **Procreate** — https://procreate.com — iPad painting, Cost: One-time purchase; Procreate Dreams (animation) is also a one-time purchase. iPad only. Manual. Source: https://toolradar.com/compare/procreate-vs-clip-studio-paint
- **Clip Studio Paint** — https://www.clipstudio.net — Comics/manga/illustration/animation. Cost: One-time purchase (Pro, EX) or paid subscription. `weak OK`. Manual. Source: https://toolradar.com/tools/clip-studio-paint/pricing
- **Affinity (by Canva)** — https://www.affinity.studio — Photo + vector + layout in one app, **free since Oct 2025** (Canva account needed); AI tools need Canva Pro. `weak OK`. Manual (unverified scripting). Source: https://www.techradar.com/pro/affinity-by-canva-2026-review
- **Adobe Photoshop / Illustrator** — https://www.adobe.com — Cost: Paid subscription (each app or CC Pro). `mid`. Drive: UXP/ExtendScript; Adobe for creativity connector does cloud edits (remove background, fill, expand, vectorize). Source: https://www.adobe.com/creativecloud/plans.html
- **GIMP / Inkscape** — https://www.gimp.org, https://inkscape.org — Free. Inkscape SVG is plain text: Claude can write SVG art directly and Inkscape CLI exports it.

### AI images (cloud) — licensing caveats
- **Midjourney** — https://www.midjourney.com — Most "artistic" look. Cost: Paid subscription (several tiers); paid plans include commercial rights; companies above a revenue threshold need a higher plan; stealth (private) mode on higher plans only.
  Drive: no official public API; manual (web). Source: https://www.eesel.ai/en/blog/midjourney-pricing
- **Nano Banana (Gemini image)** — https://gemini.google.com — Best text-in-image, consistency, conversational edits. Cost: Free tier (in the Gemini app, with limits); API is pay per use (cheaper NB2, pricier Pro). SynthID watermark.
  Drive: Gemini API. Source: https://invideo.io/blog/ai-image-model-pricing/
- **GPT Image (OpenAI)** — https://platform.openai.com — In ChatGPT plans; Cost: API pay per use, by image quality. Drive: OpenAI API. Source: same.
- **FLUX.2 (Black Forest Labs)** — https://bfl.ai — Photoreal; Cost: API pay per use (pro and klein tiers); open-weight variants are free to run locally on a `strong GPU` (ComfyUI). Check the licence of each variant (some non-commercial). Source: same.
- **Ideogram** — https://ideogram.ai — Typography/posters/logos. Cost: Free tier + pay per use through the API. Drive: API. Source: https://www.wireflow.ai/blog/ideogram-api-pricing
- **Adobe Firefly** — https://firefly.adobe.com — Trained on licensed/Adobe Stock content; most "commercially safe" pitch. In Adobe plans. Drive: Adobe connector / Firefly API.
- **Caveats for all**: pure AI images may not be copyrightable (US Copyright Office stance); never prompt living artists' names or trademarked characters for commercial work; disclose AI use where the platform asks.

## 5. 3D renders and explainers

- **Blender** — https://www.blender.org — Free open-source 3D: modelling, animation, Grease Pencil 2D, Cycles/EEVEE rendering, video sequencer.
  Local; `mid` for EEVEE, `strong GPU` for Cycles at quality (CPU works, slow). Drive: **best-scripted creative app**: full Python API (`bpy`), headless `blender -b -P script.py` renders;
  **official Blender Lab MCP** (Blender 5.1+, in the Claude directory since Apr 2026, aimed at scripting/inspection); community "MCP for Blender" (`ahujasid/mcp-for-blender`, scene building + assets).
  Sources: https://claude.com/connectors/blender, https://mcpplaygroundonline.com/blog/blender-mcp-server, r/blender.
- **Spline** — https://spline.design — Browser 3D for web scenes, interactive hero graphics. Cost: Free tier + paid plans (Hobby, Pro; per seat). `weak OK`.
  Drive: **official hosted MCP** at mcp.spline.design/mcp (OAuth, call limits per plan). Source: https://docs.spline.design/generate/spline-mcp-server
- **Meshy / Tripo** — https://www.meshy.ai — Image/text → 3D model for props. Cost: Free tier + paid plans (Meshy Pro). Drive: REST API. Use for static assets, then render in Blender.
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
- **Buffer** — https://buffer.com — Schedule to YouTube Shorts, TikTok, Instagram, etc. Cost: Free tier (3 channels, 10 queued posts) + paid plans (Essentials and Team, per channel).
  Drive: developer API + hosted MCP (requests capped by plan). Source: https://buffer.com/pricing
- **Later** — https://later.com — Visual Instagram/TikTok planner. Cost: Paid subscription (Starter, Growth, Scale). Manual (API unverified). Source: https://toolradar.com/compare/buffer-mcp-vs-later
- **Postiz** — https://postiz.com — Open-source scheduler. Cost: Free (open source) self-hosted, or paid cloud plan. API/CLI.
- **Canva** — https://www.canva.com — Thumbnails, social graphics, simple video. Cost: Free tier + paid plans (Pro). Drive: **official Canva connector** (directory): create/edit/resize/export designs. Source: https://www.canva.com
- **Thumbnails without Canva**: Photopea (free browser PSD editor), Affinity, or Claude-generated HTML/SVG rendered to PNG; AI images from §4 for backgrounds.

## 8. Project organisation (any project)

- **Notion** — https://www.notion.so — Docs + databases (content calendar, script library). Cost: Free tier + paid plans (Plus, per member). Drive: **official MCP** (mcp.notion.com, directory).
- **Obsidian** — https://obsidian.md — Local Markdown notes, private, offline. Cost: Free; Sync is a paid subscription. Drive: vault is plain Markdown files, Claude Code edits it directly; community MCPs too. `weak OK`. Source: https://www.eesel.ai/blog/obsidian-pricing
- **Trello** — https://trello.com — Kanban boards for production stages. Cost: Free tier + paid plans (Standard, per user). Drive: official connector in directory. Source: https://claude.com/marketplace/connectors/trello
- **Miro** — https://miro.com — Whiteboard for storyboards, moodboards, mind maps. Cost: Free tier (3 boards) + paid plans (Starter). Drive: official Miro MCP (directory).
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
- **Zero** → Resolve (or Kdenlive/Shotcut) · FFmpeg + Whisper + Remotion (individual licence) · Blender · Krita/Affinity/Inkscape · REAPER trial→licence later, LMMS, GarageBand, Audacity · Auphonic free tier · Spotify for Creators · YouTube Studio + Buffer free · Notion/Obsidian/Trello free. Avoid free-tier Suno for anything commercial.
- **Small (a small subscription or a small one-time purchase)** → pick ONE paid lever for the bottleneck: ElevenLabs Starter/Creator (voice), Canva Pro (thumbnails), Descript Hobbyist (talking-head editing), Kling or Runway Standard (a few AI shots), REAPER (one-time licence), Procreate, Clip Studio Pro, Midjourney Basic/Standard, Suno Pro if releasing AI songs (check terms).
- **More (a larger monthly budget)** → Adobe CC Pro (Premiere + AE + Photoshop + Firefly), Resolve Studio, Ableton Suite, Midjourney Pro (stealth), higher AI-video tiers, OpusClip Pro for volume shorts, Buffer Team.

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
