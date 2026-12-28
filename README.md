<h1 align="center">G-Labs Story Machine: AI documentary-style video maker</h1>

<p align="center"><b>Turn a topic, a script or a subtitle file into a documentary-style video - one page per step, so you review and fix things by hand before moving on.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-setup.exe"><img alt="G-Labs Story Machine: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-mac-arm64.dmg"><img alt="G-Labs Story Machine: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-mac-intel.dmg"><img alt="G-Labs Story Machine: Download Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/story-machine/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/story-machine/"><img alt="G-Labs Story Machine - AI documentary-style video maker" src="docs/media/en/cover.webp" width="860"></a></p>

AI app for story and documentary videos: writes narration, plans scenes, makes images and video via G-Labs Studio, adds voice, music and SEO, renders MP4 or exports to CapCut.

**Full guide, screenshots and videos: [duckspace.net/en/story-machine](https://duckspace.net/en/story-machine/)**

---

## Get started

### Download

Download the latest build from **[Releases](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest)**, then choose the file that matches your machine:

| Your machine | Download | Notes |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [`G-Labs-Story-Machine-setup.exe`](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-setup.exe) | Installer for any Windows PC |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`G-Labs-Story-Machine-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-mac-arm64.dmg) | macOS 12 or later |
| 🍎 **Mac with Intel chip** | [`G-Labs-Story-Machine-mac-intel.dmg`](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest/download/G-Labs-Story-Machine-mac-intel.dmg) | Older Macs |

**Not sure which chip your Mac has?** Click the  menu (top-left) → **About This Mac**:
- A **Chip** line reading "Apple M1 / M2 / M3…" → download the **arm64** build.
- A **Processor** line reading "Intel…" → download the **intel** build.

> The **Intel** build still runs on an Apple-chip Mac (through Rosetta, slower), but the **arm64** build will **not open** on an Intel Mac - so pick the right one.

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`G-Labs-Story-Machine-setup.exe`**.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. Follow the installer - you can keep the default folder or pick another. Desktop and Start Menu shortcuts are created for you.
4. Launch **G-Labs Story Machine** from the **Start Menu** or the **Desktop** shortcut.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`**, then **drag G-Labs Story Machine into the Applications folder**.
2. Go to **Applications**, **right-click** (or Control-click) **G-Labs Story Machine** → **Open** → click **Open** again in the dialog. *(The app isn't signed by Apple, so you must open it this way the **first time**; afterwards it opens normally.)*
3. If macOS says the app is **"damaged / can't be opened"**, or there's no Open button, open **Terminal** and paste:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Story Machine.app"
   ```
   Then open the app again.

</details>

FFmpeg is bundled in both builds - nothing extra to install.

### What else you need

Story Machine orchestrates; it does not generate media by itself. Before your first project, have:

- **An LLM provider** - Claude CLI, Antigravity CLI, Codex CLI (signed in on your computer) or 9Router.
- **[G-Labs Studio](https://github.com/duckmartians/G-Labs-Studio)** running with its Webhook API - for images and video. Use **5.0.7 or later** for the full, always up-to-date model list (older versions still work with the list built into the app).
- **G-Labs Voiceover** or **G-Labs Voice Studio** - for narration (not needed when you start from an `.srt` file, or if you import your own voiceover).

### First steps

1. **Sign in &amp; connect your tools** - Sign in with Google using the account that has the G-Labs Studio Max plan. In Settings, pick an LLM provider, then paste the webhook address and key for G-Labs Studio (images, video) and for Voiceover or Voice Studio (narration).
2. **Set the brief** - Enter a topic and the AI suggests ideas then writes the script, or paste your own script, or load an `.srt` file. Choose the aspect ratio, length, output language, tone and image style.
3. **Review each page, then render** - Voice → Analysis → Components → Images → Videos → SEO → Render. On every page you can edit, regenerate or drop in your own files before moving to the next step - or turn on auto-run and let the app go through every step.

[Watch the video tutorial](https://www.youtube.com/watch?v=EZgy1XUfsmM)

---

## Features

Taken from a real project, "Mai's Chili Garden".

### Setup - four ways to start

**Write a script from a topic** (the AI suggests ideas, an angle and a logline, then writes the script), from a **script** (the app splits it into sentences and voices them), from **subtitles** `.srt` (the file’s timings drive every scene, no voice generated) or from a **storyboard** - a dialogue screenplay with a consistent cast via reference images. Two run modes: **High quality** (via reference images) and **Fast** (straight text → video, no image step). Making a video like one you have seen? Drop it into **Pacing from a reference video** (optional): the app measures how long its shots last and plans your scenes to the same rhythm.

<img alt="G-Labs Story Machine: Setup - four ways to start" src="docs/media/en/setup.webp" width="760">

### Scene planning &amp; images

The LLM breaks the story into scenes, each with its own duration and prompt; images are generated through the [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) webhook. Pick from 61 sample image styles (including 11 stick-figure looks: historical cartoon, survival thriller, amber noir, prehistoric...) or describe your own and save it for later; two visual approaches: with characters, or illustration without people. For each scene you can edit the prompt, regenerate or upload your own image.

<img alt="G-Labs Story Machine: Scene planning &amp; images" src="docs/media/en/images.webp" width="760">

### Components &amp; outfits by scene

The **Components** page draws reference images for characters, locations and props; every scene automatically carries the right images for what appears in it, even when several characters have similar names. Turn on **Outfits by scene** and the AI changes clothes as the story moves on (a new day, rain, a festival...), drawing each outfit by editing the character's own image so the face stays the same. Above: the base character, her rain gear, then two scenes, each in the outfit of that scene.

<img alt="G-Labs Story Machine: Components &amp; outfits by scene" src="docs/media/en/outfits.webp" width="760">

### Video for each scene

Turn scene images into clips with G-Labs Studio’s video models, each scene with its own motion prompt. Quick-select all, the first or last few, a random set or every other scene to animate only some of them - the rest still render as stills. Use every image and video model of G-Labs Studio: Google Flow, Google Pics / Vids, Grok, Meta AI, GPT Image and Dreamina (pick each Dreamina model); the list follows G-Labs Studio by itself, and when Google retires a model the app switches to its replacement.

<img alt="G-Labs Story Machine: Video for each scene" src="docs/media/en/videos.webp" width="760">

### Voiceover, music &amp; render

Narration comes from [G-Labs Voiceover](https://duckspace.net/en/voiceover/) (Edge and CapCut voices) or [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/), or import a ready-made voiceover file. The render room has a timeline, music ducking under the voice, fade in/out, video-to-voice fitting (freeze last frame, loop or slow down) and burned-in subtitles; hit **Render Video**, **Render Slideshow** with pan/zoom effects, or **Export to CapCut** to finish by hand.

<img alt="G-Labs Story Machine: Voiceover, music &amp; render" src="docs/media/en/render.webp" width="760">

---

## Included with the G-Labs Studio Max plan

Story Machine is not sold on its own. It only opens for an account on an active **G-Labs Studio Max** plan - the license server checks the plan every time you sign in. You can buy Max inside G-Labs Studio, or buy the Max plan of the Auto Flow / Auto Vibes extensions (which includes G-Labs Studio Max).

- Sign in with Google using your own account
- Max also unlocks the G-Labs Studio MCP &amp; REST API - the channel Story Machine uses for images and video
- When Max expires the app locks; your projects stay on your computer

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows 10/11 64-bit · macOS Apple Silicon (macOS 12+) · macOS Intel |
| **You need** | An LLM provider of your own: Claude CLI, Antigravity CLI, Codex CLI, 9Router, or an API key for DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi or Mistral |
| **Images, video &amp; voice** | [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) running (webhook) for images/video, version 5.0.7 or later recommended; [G-Labs Voiceover](https://duckspace.net/en/voiceover/) or [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/) for narration |
| **Network** | Internet to sign in and receive the prompt set; the app must re-check your plan at least every 72 hours |
| **Bundled** | FFmpeg - nothing extra to install |
| **Languages** | 16 interface languages, including English and Vietnamese |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest) · the app updates itself |
| **Install note** | On Windows the installer is digitally signed by DUCKMARTIANS (if SmartScreen still appears for a new version, click *More info → Run anyway*); on macOS right-click → *Open* the first time. |

---

## Where your data lives

| What | macOS | Windows |
|---|---|---|
| Projects, images, videos, renders | `~/Documents/G-Labs Story Machine/output` | `%USERPROFILE%\Documents\G-Labs Story Machine\output` |
| Settings, keys (`.env`, `settings.json`), sign-in session | `~/Library/Application Support/G-Labs Story Machine` | `%APPDATA%\G-Labs Story Machine` |

You can move the output folder in **Settings → Output folder**. Story content is sent to the LLM provider you choose; the license server is only used to sign in, check your plan and deliver the prompt set.

---

## Troubleshooting

**"MAX plan required" after signing in** - the account isn't on an active MAX plan. Renew or upgrade, then press **Try again** (it re-checks with the server).

**"Server not responding - check that the webhook is running"** - start G-Labs Studio (and Voiceover / Voice Studio for voice) and turn on its webhook, then check the address in Settings.

**Checking a webhook says "/api/tasks returned HTTP 404"** - the address points at a different program (usually the 9Router address pasted by mistake). Copy the right address from that app's Webhook page: G-Labs Studio is `http://127.0.0.1:8765` by default, Voice Studio `http://127.0.0.1:8766`.

**An analysis batch says "AI replied with text instead of JSON"** - the LLM answered with a notice instead of a result, for example a retired model ("Claude Sonnet 4.6 is no longer available"). Pick another model in Settings and rerun that batch.

**"The webhook rejected the API key"** - copy the API key again from G-Labs Studio's Webhook API page into Settings.

**A scene says the webhook no longer has the task** - the webhook restarted or the task expired; click **Regenerate** on that scene.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it isn't signed by Apple. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Story Machine.app"`.

**An update won't install** - download the latest build manually from [Releases](https://github.com/duckmartians/G-Labs-Story-Machine/releases/latest).

---

## FAQ

**How do I get Story Machine?**<br>
Buy a G-Labs Studio **Max** plan (in [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) or the Auto Flow / Auto Vibes extensions), download the app and sign in with the same Google account. It is not sold separately and has no trial.

**Does the app generate images, video and voice itself?**<br>
No. Story Machine orchestrates: it writes and plans with the LLM you choose, sends image/video jobs to G-Labs Studio and narration to Voiceover or Voice Studio over webhooks (on your own computer by default). The limits of the service accounts you use in G-Labs Studio still apply.

**Which LLM do I need?**<br>
One of Claude CLI, Antigravity CLI, Codex CLI (signed in on your computer), 9Router, or an API key for DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi or Mistral - set it up in Settings after signing in.

**What if I already have a script or subtitles?**<br>
Choose "Make a video from a script" and the app splits and voices it, or "Make a video from subtitles" so the `.srt` timings drive every scene. You can also translate or edit the script/subtitles with the LLM and switch between the original and the translation.

**What if I don’t want video for every scene?**<br>
Use **Render Slideshow** from the images with pan/zoom effects, or choose Fast mode to go straight from text to video. The render room mixes scenes that have video with scenes that only have a still.

**Can I export to CapCut?**<br>
Yes - **Export to CapCut** on the Render page builds a CapCut draft from your scenes so you can finish by hand.

**What does the SEO page do?**<br>
It suggests a title, description, tags and thumbnail ideas for publishing on YouTube.

**Where does my data go?**<br>
Projects, images, videos and renders are saved on your computer (in your Documents folder by default). Story content goes to the LLM provider you choose. The license server is only used to sign in, check your plan and deliver the prompt set - the app keeps those prompts in memory and never writes them to disk. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

**Do I need to install FFmpeg?**<br>
No, FFmpeg is bundled in both the Windows and macOS builds.

**Can I get a refund?**<br>
Story Machine comes with the Max plan, so refunds apply to that plan: within the first 24 hours after payment. Details in the [Refund Policy](https://duckspace.net/refunds.html#en) and [Terms](https://duckspace.net/terms.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Voiceover](https://duckspace.net/en/voiceover/)
- [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/)
- [Auto Flow](https://duckspace.net/en/auto-flow/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Story Machine is independent software, not affiliated with, sponsored or endorsed by Anthropic, OpenAI, Google or ByteDance. Claude, Codex, Antigravity, YouTube and CapCut are trademarks of their respective owners. You are responsible for complying with each service’s terms.</sub>
