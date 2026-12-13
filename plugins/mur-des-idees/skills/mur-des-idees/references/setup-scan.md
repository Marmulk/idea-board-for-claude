# Taking stock of the user's setup

Before recommending tools (see toolkit.md), know what the user is working with:
- their machine;
- the software they already have;
- the connectors Claude can already use;
- the services they pay for;
- their Claude plan, budget and time.

Don't ask about skill level. Claude does the technical work through MCP servers, APIs, CLIs and scripts, so the real question is « what can Claude drive for them », not « what can they do ».

## When

- The first time you recommend tools for the project, if the brief has no `atelier` field.
- When the user says they changed computer, bought or cancelled a subscription, or installed something.
- When `atelier.verifie` is more than six months old.

## Ask first

Say in two or three lines what you will look at and that it stays on their computer and in their private board. Then wait for their OK. For example: « Je peux regarder la puissance de ton PC, les logiciels utiles déjà installés et les connecteurs branchés, pour te conseiller des outils adaptés. Rien ne sort de ton ordinateur et de ton mur. Je regarde ? »

## What to look at

### 1. The machine
Run one read-only command for the platform:
- **Windows** (PowerShell):
  - `Get-CimInstance Win32_Processor | Select Name,NumberOfCores`;
  - `Get-CimInstance Win32_ComputerSystem | Select TotalPhysicalMemory`;
  - `Get-CimInstance Win32_VideoController | Select Name,AdapterRAM`;
  - `Get-PSDrive -PSProvider FileSystem | Select Name,Free`.

  `AdapterRAM` caps at 4 GB. If `nvidia-smi` exists, use `nvidia-smi --query-gpu=name,memory.total --format=csv` for the real VRAM.
- **macOS**: `system_profiler SPHardwareDataType SPDisplaysDataType` and `df -h /`. On Apple Silicon, memory is shared: note the chip (M1–M4…) and the RAM.
- **Linux**: `lscpu`, `free -h`, `lspci | grep -i -E 'vga|3d'`, `nvidia-smi` if present, and `df -h ~`.

Then classify the machine:
- **weak**: no dedicated GPU, or under 4 GB of VRAM, or under 16 GB of RAM.
- **mid**: 6–8 GB of VRAM and 16 GB of RAM, or Apple M1/M2 with 16 GB.
- **strong**: 12 GB or more of VRAM and 32 GB of RAM, or Apple M-series Pro/Max with 32 GB or more.

### 2. Software already installed
Look only for tools that matter to the project's kind (lists in toolkit.md), by name:
- check `Get-Command` / `which` for CLIs such as `git`, `node`, `python`, `ffmpeg`, `blender`, `godot`;
- check the usual install folders, or the Windows uninstall registry keys filtered on those names, for apps such as Blender, Godot, Unity Hub, Epic Games Launcher, DaVinci Resolve, Krita, Figma, Reaper, Scrivener.

Never list everything that is installed. Keep only the matches.

### 3. Connectors
- **Already usable**: the MCP servers and connectors available in this session (for example Blender, Figma, Canva, Supabase, Vercel, ElevenLabs).
- **Worth adding**: if a tool to search the Claude connectors directory is available (a registry or « suggest connectors » tool), search it for the project's needs. Look especially for software that is installed but not connected, for example Blender installed without its MCP. Name each connector and what it would let Claude do. The user installs it themselves from Claude's settings or plugin directory.

### 4. Services and API keys
Check only whether well-known environment variables **exist**, never their value, for example:
- `MESHY_API_KEY`, `ELEVENLABS_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`;
- `REPLICATE_API_TOKEN`, `STRIPE_SECRET_KEY`, `SUPABASE_*`.

On Windows, `Test-Path env:NAME`; elsewhere, `[ -n "$NAME" ]`. Never print, log or store a value. Also ask in one line which creative subscriptions they have (Meshy, ElevenLabs, Midjourney, Adobe…).

### 5. Claude plan, budget, time
Ask once, in a single message:
- **Claude plan**: Pro, Max, Ultra, Team or Enterprise. It sets how much Claude can do itself: parallel agents, long sessions and heavy research on Max/Ultra; lighter steps and tools that work on their own on Pro.
- **Budget for tools**: free only, a few subscriptions (about 10–30 per month), or more.
- **Time** they can give the project each week, if it matters for the advice.

Don't read account or billing pages to find the plan unless the user asks you to.

## Saving it

Show a short summary and, after the user agrees, write it into the brief (`reglages/fiche`) as `atelier`:

```json
"atelier": {
  "machine": {"os": "Windows 11", "cpu": "Ryzen 7 5800X", "ram_go": 32, "gpu": "RTX 3070", "vram_go": 8, "disque_libre_go": 220, "classe": "mid"},
  "logiciels": ["Blender 4.x", "Godot 4.x", "Git", "Python", "FFmpeg"],
  "connecteurs": ["Blender", "Figma"],
  "connecteurs_suggeres": ["…"],
  "services": ["Meshy", "ElevenLabs"],
  "plan_claude": "Max",
  "budget": "petit",
  "temps_semaine_h": 10,
  "verifie": 1765700000000
}
```

Store no serial numbers, user names, file paths or key values. Update fields one by one when something changes, and refresh `verifie`.
