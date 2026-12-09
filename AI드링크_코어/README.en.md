# AI Drink Core: an AI workspace starter

![AI Drink](ai-drink/assets/cover.png)

**Want to use AI well but not sure how? Plug in this starter pack and it helps you get there on its own. All kinds of feedback welcome!**

> Think of it like an additive you pour into an engine, except you feed it to your AI. If you've only used AI in a browser so far, this helps you set up **your own AI workspace on your computer**, with the AI doing the building and explaining as you go.

- **Author**: kinphw (https://github.com/kinphw)
- **Who it's for**: people who already use AI in a browser (claude.ai, ChatGPT, Gemini, etc.) but aren't comfortable installing tools and connecting things. You don't need to be technical. Give this file to your AI, and it sets things up step by step to fit your work and your computer.
- **Language**: the guides inside are written in Korean, but **the AI talks to you in the language you pick** (한국어 / English) and adapts Korea-specific examples to where you live.
- **Tested on**: Windows with the Claude desktop app (Code tab). On Codex, Antigravity, and macOS, the AI adapts the steps, so those are **experimental**.

## What you get

| | What | What it does |
|---|---|---|
| 1 | **Connect your computer** | Lets the AI read, organize, and create files in your folders |
| 2 | **Teach it your work** | Saves your job and document standards as instructions so you don't keep repeating yourself |
| 3 | **MCP connections** | The AI uses your check-up answers to find and connect a knowledge base for your field, then looks things up as you chat. (e.g. laws, statistics, filings) |
| 4 | **Search your documents (RAG)** | Searches your own pile of documents by meaning and cites them |
| 5 | **Auto-collect** | Pulls material from websites you check every day and saves it on your computer |
| 6 | **Use it from your phone** | Sends work to the AI on your computer from your phone while you're away |
| 7 | **Three-AI relay** | Has Claude, ChatGPT (Codex), and Gemini review each other |

Never heard of MCP or RAG? That's fine. You don't need to know any of it: plug it in and the AI builds and improves your setup for you.

You don't need all of it. The AI asks what you do first and suggests where to start.

**Already have an AI setup?** It won't rebuild from scratch. The AI checks what you have against the author's practices, lists **suggested improvements in a table**, backs up your files, and applies only the ones you pick.

## How to use it (two steps)

1. Install and sign in to **an AI app that runs on your computer**. Any of these works:
   - **Claude desktop app** (claude.ai/download): use the **Code** tab (needs a paid **Pro** plan or higher). The guides were written for this app.
   - **Codex**: OpenAI's desktop app or CLI, signed in with a ChatGPT account.
   - **Antigravity**: Google's AI app, signed in with a Google account.
   - Usage limits follow each company's plans. If you already use one of them, stick with that.
2. **Drag the zip file into that app's chat** (the **Code** tab in Claude) and send it. Saying "install this" is enough.

When a penguin greets you, the setup has started, and the AI lets you know when it's done. It unzips the files, handles the installation, and asks you a few questions. It always asks first before installing anything or changing settings.

> **Uploaded it to a web chat?** On claude.ai or the ChatGPT website, the AI will stop and tell you to use a desktop app. That's expected: this builds a workspace *on your computer*, so it has to run in a local AI app.

## 🏋️ First, a quick check-up: your AI level from ★1 to ★5

Once it's installed, the AI asks you a few questions, like your first visit to a gym: how often you use AI, where you use it, and what field you work in. Then it checks your actual computer, rates your AI skill from ★1 Beginner to ★5 Master, and starts from where you are. If you already use AI well, it refines what you have instead of reinstalling. And if you're better at this than the author, it asks what it can learn from you.

It also connects sources from your field. Whether you work in accounting, law, marketing, or design, it lets the AI look up public data directly (MCP), gather daily updates on its own (auto-collect), and search your own documents by meaning (RAG).

Later on, just say "check my level" to get rated again. Level up!

## Using it from your phone (worth setting up)

If you use AI on your phone, keep one thing in mind: **a new chat in the Claude phone app doesn't use the workspace this builds.** It works the same as plain web AI.

Connect your phone as **a remote control for your computer** instead, and you can send work to your own folders, instructions, and files from anywhere. The AI helps you set this up at the end of the install (about 2 minutes).

- Keep the computer **on and awake** (both the Claude app setting and your OS power settings).
- Install the Claude app on your phone, sign in with **the same account**, and turn on Remote Control in the desktop app.
- On your phone, open **the session connected to your computer**, not a new chat.

## New versions

When a new version comes out, the AI checks now and then, tells you, and can download and update it if you want. If you downloaded it yourself, drop the new zip into the chat the same way. Only the changed parts are replaced; your edits, your notes (`내기록`, "my notes"), and anything you've built stay as they are.

## Feedback — all kinds welcome

After installing, the AI asks whether to send the author what it ran into during the install. About a week later, when you finish a task, it checks in once to see how it's going (five questions, ~2 minutes). It shows you everything it would send, and **sends it only if you say "send"**. No names, contacts, or work content. Say "no thanks" and it won't ask again. You can also say "send drink feedback" anytime.

If your setup does something better than what's in the pack, the AI may ask whether to share the idea in generalized form (no originals, company names, or work details). Shared ideas go into the next version for everyone, with your nickname credited if you like.

## Add-ons

Task-specific **add-ons** (such as report writing or accounting) are optional packs that plug into this core. Drop them into the chat **together with** the core zip and the AI installs the core first. (Current add-ons are Korean-only.)

## What's *not* inside

There are no programs, databases, or other people's data inside. It contains **only blueprints and guides**, and your AI builds what fits your computer. Because there are no executable files, you can read everything the AI will be asked to do ahead of time. If it needs to install something or write and run a small program, it asks first, and if anything breaks, that same AI can help fix it.

## Stay safe

- Handle payments, sign-ups, accepting terms, and typing passwords yourself. The AI won't do them for you.
- On a work computer, check your company's AI and security policy first.
- Don't paste API keys into the chat; enter them yourself the way the AI shows you.

## What's inside

```
README.md / README.en.md  <- for people (Korean / English)
설치안내.md      <- install & update order the AI follows ("install guide")
DRINK.json       <- version and file list (used for updates)
ai-drink/        <- the skill registered with your AI
  ├ SKILL.md      the guide's role and overall map
  ├ 드링크/       install/update procedure, architecture, build steps, changelog
  ├ 가이드/       8 topic guides
  ├ 규칙/         guidance principles, security & rights, best-practice checklist
  └ assets/       penguin and cover images
```
