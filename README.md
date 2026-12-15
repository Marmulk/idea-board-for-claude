<p align="right"><b>English</b> · <a href="README.fr.md">Français</a></p>

<p align="center"><img src="docs/banner.png" alt="Idea board · Mur des idées" width="100%"></p>

<h3 align="center">An idea board that Claude keeps for you.</h3>

<p align="center">
<b>1.</b> You type or dictate an idea.&nbsp;&nbsp;
<b>2.</b> Claude files it and links it to the others.&nbsp;&nbsp;
<b>3.</b> It develops it with you, and tracks it while it works on your project.
</p>

<p align="center"><img src="docs/demo.gif" alt="Typing an idea: Claude files it under Combat and draws its threads" width="100%"></p>

## Install

In Claude Code:

```
/plugin marketplace add Marmulk/idea-board-for-claude
/plugin install idea-board@idea-board
```

Then say: **"Make me an idea board for my project"**. Claude creates your board and gives you the link. That's it.

**With Codex too.** Codex can't open the board, but it can work with it through files. In Codex:

```
codex plugin marketplace add Marmulk/idea-board-for-claude
```

Then install **Idea board** from the plugins list, and ask Codex for *"an inspiration board for my idea"* or to *"draw the ideas on my board"*. The board hands Codex a file (« Import, export » in the Inspirations view) and imports what Codex prepares in one click.

<sub>Works in English and French · [page en français](README.fr.md). Needs Claude Code signed in to claude.ai, for example the Code tab of the Claude app.</sub>

---

## Your ideas, on one board

One coloured zone per theme, and threads between the ideas that go together. Each card shows where it stands: **idea**, **to decide**, **later**, **in progress**, **done**.

![The board, with threads between ideas](docs/board_en.png)

## Develop an idea with Claude

One click, and Claude lays out the **heart** of the idea, **2 or 3 variants** with their size, the **real choice** to make, the **tools** that fit your computer, the **risks** and a **first step**. Pick a variant with **« Keep this one »** and it goes into your idea. Then ask *"launch it in a new conversation"*: Claude starts working on it, already briefed.

![A development made with Claude: variants on the left, the real choice, tools and first step on the right](docs/develop_columns_en.png)

## Every idea keeps its story

While Claude works on your project, it moves the cards along and writes what it did on each one, with screenshots and before / after pairs.

<p align="center"><img src="docs/log_en.png" alt="A work log with a before / after pair" width="480"></p>

---

<details>
<summary><b>Everything else it can do</b></summary>

<br>

- **A list view**, grouped and sorted, with filters by status and theme.
- **Status capsules**: on the left of the board, one capsule per status (in progress, to decide, ideas, later, done) shows how many ideas it holds; tap one to list them and jump straight to any card.
- **One board per project**: tap the board's name to switch boards or start a new one. Each project folder gets its own board: Claude makes one when you talk ideas in a new folder, and the desktop app gives one to every folder you work in with Claude Code.

  ![The list view](docs/list_en.png)
- **Inspirations**: a third view, a picture board of what inspires the project (games, characters, history, places, art, music), each with what you take from it and threads to the ideas it inspired. Each idea shows « Inspired by ». Give Claude an idea and ask for an inspiration board: it researches similar works and other sources, picks what to take from each, and fills the board with pictures.
- **Codex and other assistants**: the board exports itself to a file and imports a folder back: inspirations, or pictures for your ideas (Codex can draw them). Installed as a desktop app, it keeps the file up to date in your project folder and spots what Codex left there.
- **A project brief**: your vision, pillars, constraints, taste and hard « no »s. Claude reads it before working on ideas.
- **A method** Claude follows to turn a dictated ramble into clean cards, rank ideas (impact, effort, appetite), record decisions, say where the project stands, and brainstorm.
- **A toolkit** of about 250 tools for games, writing, apps, video, music and art. With your OK, Claude looks at your computer, software and subscriptions, and recommends what fits. It checks prices live, and checks for news once a month.
- **Launch in one click**: install the board as a desktop app from the Claude app (« Install as app »). Two buttons then open a new conversation in your project folder, or start Claude Code there right away.
- **Things to ask Claude**: *"Write the brief for my project"*, *"What should I do next?"*, *"Where does the project stand?"*, *"Give me ideas for the combat"*, *"Note that for later"*.

</details>

<details>
<summary><b>What the plugin runs, and your data</b></summary>

<br>

- **A reminder** (hook): on each message, one `echo` of a short text that reminds Claude to check the board. It reads nothing, writes nothing and reaches no network host. It works on macOS, Linux and Windows.
- **The skill** uses only Claude's own claude.ai artifact tools, on your account, to publish your board, read and write its database, and upload log screenshots. It downloads nothing and installs no package.
- **The page** (`board/index.html`) is plain, readable HTML, CSS and JavaScript, with no external scripts, fonts or trackers. Installed as a desktop app, it can launch programs only if you allow it, and only for its two launch buttons. With the same permission it lists your Claude Code project folders (`~/.claude/projects`) to give each its board, and only if you tick « Keep an up-to-date copy », it writes `.mur-des-idees/` in your project folder and reads what another assistant prepared there.
- **Your data**: the board is private. Only you can see it unless you share it from claude.ai, and anyone you share it with can read it but not change it. Your ideas live in your page's database, on your account.

You can also install from a terminal: `claude plugin marketplace add Marmulk/idea-board-for-claude`, then `claude plugin install idea-board@idea-board`.

</details>

<p align="center"><sub>MIT licence · <a href="LICENSE">LICENSE</a></sub></p>
