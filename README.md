<p align="center"><img src="docs/banner.png" alt="Idea board · Mur des idées" width="100%"></p>

<p align="center"><b>An idea board for Claude Code.</b><br>
Type or dictate an idea: Claude files it, links it to the others, develops it with you,<br>and keeps track of it while it works on your project.</p>

<p align="center"><a href="#install">Install</a> · <a href="#use">Use</a> · <a href="#what-the-plugin-runs">What it runs</a> · <i>Le mur existe aussi en français.</i></p>

---

## Your ideas, on one board

Each theme gets its own coloured zone, and threads link the ideas that go together. Every card shows its status: **idea**, **to decide**, **later**, **in progress** or **done**. Zoom out and each zone turns into a summary. Filter by status or theme, dictate with your voice, undo any change.

![The board, with threads between ideas](docs/board_en.png)

## Develop an idea with Claude

<img src="docs/develop_en.png" alt="A development made with Claude" width="340" align="right">

One button in the idea panel. Claude reads the idea, the ideas linked to it, your project brief and your setup, then lays out:

- **the heart** of the idea, and why it fits your project (or not);
- **two or three variants**, each with its size and what it changes for the player;
- **the real choice** to make;
- **how to make it**, with the tools that suit your machine and your subscriptions;
- **inspirations, risks and a first step**.

**« Keep this one »** writes the chosen variant into the idea.

Then hand it off. Install the board as a desktop app from the Claude app (« Install as app »), and two buttons appear:
- **Conversation in the app** opens a new conversation in your project's folder, with the development ready to send.
- **Start right away** starts Claude Code there, already at work.

Or ask Claude in any conversation: *« launch these three ideas in separate conversations »*. It starts one briefed conversation per idea.

<br clear="right">

## A work log on every idea

As Claude works on your project, it moves the matching cards to **in progress**, then **done**. It also writes dated steps in their log, with screenshots and before / after pairs. The latest screenshot becomes the card's picture. Click one to zoom in and look at the details.

<p align="center"><img src="docs/log_en.png" alt="A work log with a before / after pair" width="520"></p>

## Claude knows your project

- **A project brief** keeps your vision, your pillars, your constraints, your taste and your hard « no »s. Claude reads it before any work on ideas.
- **A method**: guides that Claude follows to capture a dictated ramble as clean cards, prioritise (impact, effort, appetite), record decisions so settled questions stay settled, review where the project stands, and brainstorm.
- **A toolkit** of about 250 tools for games, writing, apps, video, music and art. Each tool lists its cost model, the machine it needs, and how Claude can drive it. With your OK, Claude takes stock of your computer, your software, your connectors and your Claude plan, then recommends what fits. It looks prices up live, never from memory. Once a month it checks what has changed.

## Also a list

![The list view](docs/list_en.png)

---

## Install

In a Claude Code session:

```
/plugin marketplace add Marmulk/mur-des-idees
/plugin install mur-des-idees@mur-des-idees
```

Or from a terminal:

```
claude plugin marketplace add Marmulk/mur-des-idees
claude plugin install mur-des-idees@mur-des-idees
```

You need Claude Code with the claude.ai artifacts tools, for example the Code tab of the Claude app, signed in to your claude.ai account.

## Use

1. Ask Claude: *"Make me an idea board for my project"* (« Fais-moi un mur d'idées pour mon projet »).
2. Claude creates your page and explains what it uses. It turns each part on only with your consent.
3. Open the link. A welcome screen asks for the language (English or French), the project's name and its kind: a game, a book or a script, an app or a product, or a bit of everything.

Then talk to Claude as usual. When you work on the project, it mentions the related ideas in a line or two and logs its work on their cards. Say *"note that for later"* and the idea goes on the board. You can also ask:

- *"Write the brief for my project"*
- *"Develop this idea"*
- *"What should I do next?"*
- *"Where does the project stand?"*
- *"Give me ideas for the combat"*

## What the plugin runs

- **A reminder** (hook): on each message, one `echo` of a short text that reminds Claude to check the board. It reads nothing, writes nothing and reaches no network host. It works on macOS, Linux and Windows.
- **The skill** uses only Claude's own claude.ai artifact tools, on your account, to:
  - publish your board page;
  - read and write its database;
  - upload the log screenshots.

  It downloads nothing and installs no package.
- **The page** (`board/index.html`) is plain, readable HTML, CSS and JavaScript, with no external scripts, fonts or trackers. Installed as a desktop app, it can launch programs on your computer, but only if you allow it, and only for the two buttons above.

## Your data

The board is private: only you can see it, unless you share it yourself from claude.ai. Your ideas live in your page's database, on your account. Anyone you share it with can read it but cannot change it.

## Licence

[MIT](LICENSE)
