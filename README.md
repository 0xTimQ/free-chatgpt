<div align="center">

<a href="https://github.com/0xTimQ/free-chatgpt">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="free-chatgpt: a free, open-source voice and screen agent for your Mac, an alternative to OpenAI Skydive" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Cost](https://img.shields.io/badge/the_app-$0-0e9e6a?style=flat-square)](#-what-is-this)
[![Platform](https://img.shields.io/badge/macOS-14%2B-1F1E1D?style=flat-square&logo=apple&logoColor=white)](#-step-1-check-your-mac)
[![License](https://img.shields.io/badge/app_license-MIT-1f7a5a?style=flat-square)](#-license--disclaimer)
[![Stars](https://img.shields.io/github/stars/0xTimQ/free-chatgpt?style=flat-square&logo=github&color=0e9e6a)](https://github.com/0xTimQ/free-chatgpt/stargazers)
[![Checked](https://img.shields.io/badge/checked-2026--12--15-1f7a5a?style=flat-square)](#-license--disclaimer)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

**[📌 What is it?](#-what-is-this)** &nbsp;·&nbsp;
**[⚡ Short version](#-the-short-version)** &nbsp;·&nbsp;
**[✅ Requirements](#-step-1-check-your-mac)** &nbsp;·&nbsp;
**[📥 Install](#-step-2-install-the-app)** &nbsp;·&nbsp;
**[🔑 Permissions](#-step-3-give-it-permissions)** &nbsp;·&nbsp;
**[🧪 Demo](#-step-4-try-the-demo)** &nbsp;·&nbsp;
**[🔌 Model](#-step-5-connect-a-model)** &nbsp;·&nbsp;
**[🧯 Fixes](#-troubleshooting)**

<sub>⭐ If this saves you time, star the repo so others can find it, and follow <a href="https://x.com/0xTimQ">@0xTimQ</a> for new free AI tools.</sub>

**Unofficial community guide. Not an OpenAI product and not affiliated with OpenAI.**

</div>

---

## 📌 What is this?

A step-by-step setup guide for a free and open-source **voice and screen agent for macOS**. You talk, it looks at your screen and clicks for you. It describes itself as an open-source alternative to OpenAI's Skydive. This repo does not contain the app's code: you install it from its original source, and the guide just makes that easy.

| | |
|---|---|
| **What it does** | Listens to your voice, streams your screen to a model, then plans and performs the clicks and typing |
| **Runs on** | macOS 14 or later |
| **Needs** | Command Line Tools (no Xcode) and Python 3.11+ or [uv](https://docs.astral.sh/uv/) |
| **Models** | OpenAI, Anthropic, Gemini, OpenRouter, a local model (Ollama, LM Studio, vLLM), or your ChatGPT plan through the Codex CLI |
| **App license** | MIT, free even for commercial use |
| **Cost** | The app is **$0**. It needs a model to do real work: a local model costs nothing, an API key costs whatever the provider charges |

**Why look at it?**
- 💸 **Free app:** open source, no subscription
- 🧪 **Try it with no key:** a built-in demo mode runs offline
- 🔒 **Your choice of model:** pick a local one and nothing leaves your Mac
- 🛑 **Safe by default:** it starts in dry run and clicks nothing until you allow it

**How is it different from Skydive?** [Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) is OpenAI's own agent for the ChatGPT Mac app. According to OpenAI's help page (checked 2026-12-15) it is not included with ChatGPT Plus, and the Pro plans include it everywhere except the EEA, the UK and Switzerland. The app in this guide is a separate project. It is not Skydive and not made by OpenAI, and we have not tested it against Skydive.

## ⚡ The short version

You need a Mac with macOS 14+, the Command Line Tools and Python 3.11+ (or uv). Then:

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

Allow the three permissions it asks for, pick **Demo** to try it without a key, then connect a model when you want it to do real work. Details below.

## ✅ Step 1: Check your Mac

| Need | Check it |
|---|---|
| macOS 14 or later | `sw_vers -productVersion` |
| Command Line Tools | `xcode-select -p`. If it fails, run `xcode-select --install` |
| Python 3.11+ **or** uv | `python3 --version`, or install [uv](https://docs.astral.sh/uv/) |

You do **not** need Xcode. Windows and Linux are not supported yet.

## 📥 Step 2: Install the app

Run this in Terminal:

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

`make app` sets up the Python part in a `.venv` folder and builds `Freefall.app` in one command. The app starts its own background "brain" when you open it and stops it when you quit.

> The build is ad-hoc signed on your own Mac. If you ever rebuild it, macOS may quietly stop honoring the permissions you granted. See [Troubleshooting](#-troubleshooting).

## 🔑 Step 3: Give it permissions

When you first open the app, onboarding walks you through each one and opens the right System Settings page.

| Permission | Why the app needs it |
|---|---|
| **Screen Recording** | Sends frames of your screen to the model |
| **Accessibility** | Presses buttons, focuses fields, types text, and notices when you touch the mouse |
| **Microphone** | Push to talk. Only open while you hold ⌃Space |
| **Input Monitoring** | Only if macOS refuses without it |

**Privacy, in plain words.** While it runs, the app sends your screen, your voice and the text of the app you are using to the model provider you picked. It shows this before it sends anything and says there is no telemetry. If that is a problem, use a local model, or switch **Settings > Privacy** to Private mode so only one app is captured.

## 🧪 Step 4: Try the demo

No key, no network, nothing to pay.

1. In onboarding, choose **Demo** as the model. It is a scripted model, so it only handles simple commands.
2. Hold **⌃Space** (Control and Space), say a simple command such as "scroll down", and let go. You can also type it in the popover.
3. Watch the companion on your screen. It is in **dry run**, so it shows where it would act and clicks nothing.

Prefer the terminal?

```bash
make demo      # scripted dry run, no key needed
make doctor    # tells you what is missing and how to fix it
```

To stop at any time, press **Esc twice** within one second.

## 🔌 Step 5: Connect a model

For real tasks the app needs a model to do the planning. Pick one:

| Option | What you need | Cost |
|---|---|---|
| **Local model** (Ollama, LM Studio, vLLM) | A server running on your Mac | Free, and nothing leaves your machine |
| **OpenRouter** | One API key, gives you most models | Pay per use |
| **OpenAI, Anthropic or Gemini** | Your own key from that provider | Pay per use |
| **Your ChatGPT plan** | The Codex CLI installed and signed in (`codex login`), then **Settings > Models > Use my ChatGPT plan** | Uses your existing plan |

Paste a key in onboarding or in Settings and it is stored in your login Keychain. After that:

- **Start in dry run.** Check that the plan on your real screen looks right before you allow any clicks.
- **Drive mode** uses your real mouse and keyboard and has to be switched on in Settings with "Allow Drive mode".
- **Background mode** acts inside another app through Accessibility while your pointer stays where it is.
- **Guide mode** only explains and points. It never clicks.

Results depend on the model you choose. We have not tested how well it performs with any of them.

## 🧯 Troubleshooting

| Problem | What it means | Fix |
|---|---|---|
| The app says it cannot find its brain | The Python part was not set up | In the `freefall` folder run `make app`, then click **Retry** |
| Something is missing and you do not know what | Setup is incomplete | Run `make doctor`. It explains the fix in plain words |
| `make: command not found` or compiler errors | The Command Line Tools are missing | Run `xcode-select --install` |
| Permissions stopped working after a rebuild | Every ad-hoc build has a new signature, so macOS ties the old permissions to the old build | Use `make app-stable`, which signs every rebuild with a local identity so permissions stay |
| It plans actions but clicks nothing | You are in dry run | Switch the mode in the popover. Drive mode also needs "Allow Drive mode" in Settings |
| It acts when you did not expect it | A mode that acts is on | Press **Esc twice**. Touching the mouse or keyboard also pauses it |
| Works on Windows or Linux? | Not supported yet | It needs macOS 14 or later |
| Skydive is missing in ChatGPT | That is OpenAI's own app, not this guide | See OpenAI's [Skydive help page](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) for who gets it |

For mistakes in this guide, [open an issue here](https://github.com/0xTimQ/free-chatgpt/issues/new).

## 📜 License & disclaimer

The text of this guide and its images: MIT. See [LICENSE](LICENSE). The app has its own license, see its repository.

**Not affiliated with, endorsed by or connected to OpenAI.** "ChatGPT", "OpenAI" and "Skydive" are trademarks of their owners and are used here only to describe what the app is an alternative to. This is an unofficial community guide. We make no performance or benchmark claims. The app can see your screen and control your computer, so review what it is allowed to do and use it at your own risk.

---

<div align="center">

⭐ **Star this repo if it saved you money** · Found a problem? [Open an issue](https://github.com/0xTimQ/free-chatgpt/issues/new)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

<sub>Made by [@0xTimQ](https://x.com/0xTimQ)</sub>

<sub>Credits: the app in this guide is <a href="https://github.com/walidboulanouar/freefall">Freefall</a> by walidboulanouar, MIT license. Not copied or redistributed here. Facts checked against its README and OpenAI's Skydive help page on 2026-12-15</sub>

</div>
