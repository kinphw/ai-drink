# AI Drink: a starter for building your own AI workspace (beta)

**English** · [한국어](README.ko.md)

![AI Drink](AI드링크_코어/ai-drink/assets/cover.png)

This is for people who want to use AI *well* without getting lost in setup guides. Drop one zip file into an AI app on your computer, say "install this", and it sets up a workspace that fits your machine and your work. It's free.

There is no installer program or executable inside, just **Markdown blueprints and instructions written for the AI**. Your AI reads them, checks your computer, and builds the setup itself.

## Download

**[Download the latest version (zip)](https://github.com/kinphw/ai-drink/releases/latest/download/AI-Drink-core.zip)** · [Release notes](https://github.com/kinphw/ai-drink/releases)

## Install

At the start, the AI asks whether you want to continue in **English or Korean**. The guides inside are written in Korean, but the AI talks to you in your language and adapts Korea-specific examples to where you live. Tested on Windows with the Claude desktop app (Code tab). Codex, Antigravity, and macOS are experimental, and the AI adapts the steps for them.

1. Install **an AI app that runs on your computer**. Any one of these works:
   - **Claude desktop app**: open the **Code** tab at the top (needs a paid Pro plan or higher). The guides were written for this app.
   - **Codex**: OpenAI's app, signed in with a ChatGPT account.
   - **Antigravity**: Google's app, signed in with a Google account.
2. **Drag the zip file into the app's chat and say "install this".** The AI unzips the files and handles the installation. A penguin greets you when it starts, and the AI lets you know when it's done.

> This doesn't work in **web chats** like claude.ai or chatgpt.com. Because it builds a workspace on your computer, it needs an AI app running locally.

## Using it from your phone (worth setting up)

If you use AI on your phone, one catch: **starting a new chat in the Claude phone app won't use the workspace this builds.** It's just plain web AI.

Connect your phone as **a remote control for your computer** instead, and you can send tasks to your own folders, instructions, and files from anywhere and get results back. The AI helps you set this up at the end of the install (about 2 minutes).

- Keep your computer **on and awake** (check both the Claude app setting and your OS power settings).
- Install the Claude app on your phone, sign in with **the same account**, and turn on Remote Control in the desktop app.
- On your phone, open **the session connected to your computer**, not a new chat.

## What you get

| | What | What it does |
|---|---|---|
| 1 | **Connect your folders** | The AI reads and organizes files on your computer and saves the results there |
| 2 | **Tell the AI about your work** | Write down what you do and how your documents should look once, so you don't have to explain it every time |
| 3 | **Let the AI fetch what you need** | The AI looks up public sources like laws, statistics, and filings while you chat |
| 4 | **Search your own pile of documents** | The AI searches your files by meaning, not just keywords, and cites what it finds |
| 5 | **Collect daily updates for you** | The AI gathers new posts from sites you check every day and saves them on your computer |
| 6 | **Send work from your phone** | Send a task from your phone to the AI on your computer while you're away and get the result back |
| 7 | **Have AIs check each other** | Claude, ChatGPT, and Gemini review each other's answers |

You don't need to know terms like MCP or RAG. The AI explains them in plain language when they come up, and you decide what you want to set up.

You don't need all of it. The AI asks what you do first and suggests where to start.

**Already have an AI setup?** It won't reinstall over it. Say "check my setup" and it compares what you have with the author's practices, lists **suggested improvements in a table**, backs up your files, and applies only the ones you pick.

## Safety and privacy

- You can inspect everything beforehand. The exact contents of the zip are in [`AI드링크_코어/`](AI드링크_코어/) in this repo, with no executables. (The guides are in Korean; [README.en.md](AI드링크_코어/README.en.md) summarizes them in English.)
- The AI always asks before installing anything or changing settings. It never pays, signs up, or types passwords for you.
- **Feedback goes out only if you approve it.** Right after installing, and once more about a week later, the AI asks whether to send feedback to the author. It shows you everything first and sends it (to the author's Google Form) only after you say "send". No names, contacts, or work content.
- **On a work computer**, check your company's policy first. Trying it on a personal computer first is a good idea.

## Feedback and issues

- Share feedback when the AI asks after installing, or open an [issue](https://github.com/kinphw/ai-drink/issues).
- If you get stuck, ask the same AI first: "I got stuck here while installing AI Drink." It can usually fix it.

## License

Text (Markdown) is [MIT](LICENSE). Images (`assets/`) are excluded.
