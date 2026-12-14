# Idea board · Mur des idées

An idea board for Claude Code. You type or dictate an idea. Claude puts it in the zone for its theme and draws a thread to the ideas it goes with. While Claude works on your project, it points out the board ideas that relate to the task, moves their cards to "In progress" and then "Done", and keeps a work log with screenshots on each idea.

> **Also in French.** The board, the welcome screen and the settings come in English and French: pick the language on the welcome screen and change it any time in the settings. *Le mur existe aussi en français.*

![The idea board, with threads shown](docs/board_en.png)

## What's inside

- **The board**: a private page on claude.ai (an artifact) with a dark, studio-style look. It has:
  - a coloured zone for each theme, with threads between ideas;
  - a zoom that shows a summary of each zone when you are zoomed out;
  - a list view, grouped and sorted;
  - filters by status and theme;
  - voice dictation and undo.

  Four floating islands keep the board clear from edge to edge.
- **Statuses**: idea, to decide, later, in progress, done.
- **The idea panel**: a wide side panel with the idea, its theme and status, its log and its links. One button opens it as a two-column sheet.
- **Develop with Claude**: one button in the idea panel. Claude reads the idea, its linked ideas, the project brief and your setup, then lays out:
  - the heart of the idea and why it fits;
  - two or three variants, each with its size and what it changes;
  - the real choice to make;
  - the tools that suit your machine and subscriptions;
  - inspirations, risks, and a first step.

  « Keep this one » writes the chosen variant into the idea. Install the board as a desktop app from the Claude app (« Install as app ») and two buttons appear: « Conversation in the app » opens a new Claude conversation in the project's folder with the development ready to send, and « Start right away » starts Claude Code in a terminal there, already working on it. In the browser, the board copies the message instead. For conversations that start on their own, ask Claude in any conversation, e.g. « launch these three ideas in separate conversations »: it reads their cards and starts one briefed conversation per idea.
- **The work log**: each idea has dated work steps with screenshots, optionally shown as before / after pairs. The latest screenshot becomes the card's thumbnail. Click a screenshot to open it full screen. You can zoom (wheel, double-click, + / −) and drag it to look at details.
- **A skill** that teaches Claude to create your board, read it and keep it up to date.
- **A method for working with ideas**: a set of guides that Claude reads depending on the situation.
  - **Capture**: it splits a dictated ramble into clean cards, spots duplicates and ties threads.
  - **Develop**: it offers variants, real trade-offs, inspirations, risks and a first step.
  - **Prioritise**: it scores ideas on impact, effort and appetite, and gives the next three things to do.
  - **Decide**: it records each decision with its reason, so settled questions stay settled.
  - **Review**: it says where the project stands, what is stalled, and what waits for a decision.
  - **Brainstorm**: it proposes new ideas that fit your project.
- **A toolkit**: catalogues of about 250 tools for games, writing, apps and products, and video, music and art. They were researched in December 2026 with their sources. Each tool lists its cost model (free, free tier, subscription…), the PC it needs, and how Claude can drive it (connector, MCP, API, command line). With your OK, Claude takes stock of your setup: your computer's power, the software installed, the connectors enabled, your services and your Claude plan. Then it recommends tools that fit you, and suggests connectors worth adding. Prices are not stored: Claude looks them up live on the vendor's page when you ask. Once a month, when you next ask about tools, Claude checks what has changed for your project: new tools and connectors, shutdowns, licence changes. It tells you, and adapts its advice right away.
- **A project brief**: it holds your vision, pillars, constraints, taste and hard « no »s. Claude reads it before any work on ideas, and the board's own suggestions use it too.
- **A reminder** (hook) that, on each message, reminds Claude to check the board when you work on the project. It works on macOS, Linux and Windows, with or without Git Bash.
- **Four kinds of project** set the starting themes: a video game, a book or a script, an app or a product, or a bit of everything. You can edit the themes freely.

![The list view](docs/list_en.png)

## Requirements

- Claude Code with the claude.ai artifacts tools (for example the Code tab of the Claude app, signed in to your claude.ai account).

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

## Use

1. Ask Claude: "Make me an idea board for my project" (or, in French, « Fais-moi un mur d'idées pour mon projet »).
2. Claude creates your page and explains what it uses: its database, dictation, Claude's help to link ideas, and images in the log. It turns these on only with your consent.
3. Open the link. A welcome screen asks for the language, the project's name and its kind.

Then talk to Claude as usual. When you ask it to work on the project, it checks the board, mentions the related ideas in a line or two, and logs its work on their cards. Say "note that for later" and the idea goes on the board.

You can also ask Claude, for example:
- "Write the brief for my project"
- "Develop this idea"
- "What should I do next?"
- "Where does the project stand?"
- "Give me ideas for the combat"

## What the plugin runs

- **The hook** runs one shell command on each message you send: `echo` of a short reminder text. It reads nothing, writes nothing and reaches no network host.
- **The skill** only uses Claude's own claude.ai artifact tools, on your account, to:
  - publish your board page (`board/index.html` and `board/thumb.png` from this plugin);
  - read and write the board's database;
  - upload the log screenshots you or Claude add.

  It downloads nothing, installs no package and calls no other service.
- **The page** (`board/index.html`) is plain, readable HTML, CSS and JavaScript with no external scripts, fonts or trackers. It talks only to its own artifact database and, when you use it, the browser's speech recognition for dictation.

## Your data

The board is private: only you can see it unless you share it yourself from claude.ai. Your ideas live in your page's database, on your account. If you share the board, others can read it but cannot change it.

## Licence

[MIT](LICENSE)
