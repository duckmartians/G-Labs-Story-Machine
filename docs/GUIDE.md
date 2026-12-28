# G-Labs Story Machine: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/story-machine](https://duckspace.net/en/story-machine/)

---

## Sign in (included with the G-Labs MAX plan)

**Story Machine is not sold on its own.** It opens for **your account on an active G-Labs Studio MAX plan**: sign in with Google using that account, and the license server checks your plan every time. A MAX plan bought through G-Labs Studio, Auto Flow or Auto Vibes counts too, since it includes G-Labs Studio Max. If the account isn't on MAX, the app shows **"MAX plan required"** - renew or upgrade, then press **Try again**.

- Every mode, style and feature is open to an account on an active MAX plan.
- The app needs the internet to sign in and receive its prompt set, and must re-check your plan at least every **72 hours**. When the plan expires the app locks; your projects stay on your computer.

The app **updates itself**: it checks GitHub Releases and downloads the new version from inside the app - on Windows it runs the new installer, on macOS it opens the new `.dmg` for you to drag into Applications.

---

## First run

1. **Open the app and sign in with Google** using your G-Labs MAX account.
2. **Open Settings** (left rail) and connect your tools: choose the LLM provider, then paste the webhook address + API key of G-Labs Studio (images/video) and of Voiceover or Voice Studio (voice).
3. **Set the brief on the Setup page**: choose how to start (topic, script, subtitles or storyboard), then aspect ratio, length, output language, tone and image style.
4. **Walk through the pages** - for a script: Voice → Analysis → Components → Images → Videos → SEO → Render. On each page you edit, regenerate or drop in your own files before moving on; or turn on **auto-run** and let the app go through every step.
5. **Render** the finished MP4 (video or slideshow), or **Export to CapCut** to finish by hand.

---

## Features

![G-Labs Story Machine](media/en/cover.webp)

- **Four ways to start** - **write a script from a topic** (the AI suggests ideas, an angle and a logline, then writes the script, which you then turn into a video), your own **script** (split into sentences and voiced), a **subtitle** `.srt` file (its timings drive every scene, no voice generated), or a **storyboard** - a dialogue screenplay with a consistent cast via reference images.
- **Two run modes** - **High quality** (through scene images) and **Fast** (straight text → video, no image step; faster and cheaper).
- **One page per step** - every step of the pipeline is its own page where you review, edit, regenerate or upload your own image/clip before going on. Or turn on **auto-run** from start to finish.
- **A consistent cast** - the **Components** page draws reference images for characters, locations and props; every scene automatically sends the right images for what appears in it, even when several characters have similar names.
- **Outfits by scene** - the AI gives characters a different outfit when the story calls for it (a new day, rain, work, a festival...) and draws each outfit by editing the character's own image, so the face stays the same.
- **Two ways to picture the story** - with recurring characters, or people-free illustrative b-roll (objects, places, light).
- **61 sample image styles** - from documentary photography, 3D animation and watercolour to 11 stick-figure looks (historical cartoon, survival thriller, amber noir, prehistoric...); or describe your own and save it for later.
- **Every model of G-Labs Studio** - images and video from Google Flow, Google Pics / Vids, Grok, Meta AI, GPT Image and Dreamina (pick each Dreamina model). The list follows G-Labs Studio by itself, and when Google retires a model the app switches to its replacement.
- **Translate & copy-edit** - translate or polish a script/subtitle with the LLM before production, with an original ↔ translation toggle.
- **Voiceover, music & render room** - timeline, music ducking under the voice, fade in/out, video-to-voice fitting (freeze last frame, loop or slow down), burned-in subtitles; render a video or a pan/zoom slideshow, or export a CapCut draft.
- **SEO** - title, description, tags and thumbnail ideas for YouTube.
- **Restore points** - go back to an earlier state of a project; restoring first saves a new point, so it can be undone too.
- **16 interface languages** - English, Tiếng Việt, हिन्दी, Türkçe, Português, 简体中文, اردو, বাংলা, Русский, Español, ไทย, العربية, Deutsch, Bahasa Indonesia, 한국어, Українська.

---

## Modes &amp; pages

### 🎬 Setup

![Setup](media/en/setup.webp)

Pick how to start - **Write a script from a topic**, **Make a video from a script**, **from subtitles** or **from a storyboard** - and the run mode (**High quality** or **Fast**). Then set aspect ratio, length, output language, tone, narrative approach and image style. Making a video like one you have seen? Drop it into **Pacing from a reference video** (optional): the app measures how long its shots last and plans your scenes to the same rhythm. The pages that follow depend on how you started:

| Start from | Pages |
|---|---|
| Topic | Setup → Idea → Angles → Logline → Write script, then on into the Script flow |
| Script | Setup → Voice → Analysis → Components → Images → Videos → SEO → Render |
| Subtitles (`.srt`) | Setup → Analysis → Components → Images → Videos → SEO → Render |
| Storyboard | Setup → Script → Components → Shot plan → Images → Videos → SEO → Render |

The **Components** page appears when the narrative approach has characters.

### 🖼 Analysis &amp; Images

![Images](media/en/images.webp)

The LLM breaks the story into scenes, each with its own duration and prompt; images are generated through the G-Labs Studio webhook. Per scene you can edit the prompt, regenerate, or upload your own image.

### 🧑‍🎨 Components &amp; outfits

![Components](media/en/outfits.webp)

Before drawing scenes, the app lists the characters, locations and props from the analysis, writes a description and draws a reference image for each (or upload your own). Every scene automatically carries the images of what appears in it. Turn on **Outfits by scene** and main characters change clothes as the story moves on - each outfit is drawn by editing the character's own image, only the clothes change.

### 🎥 Videos

![Videos](media/en/videos.webp)

Turn scene images into clips with G-Labs Studio's video models, each scene with its own motion prompt. Quick-select all, the first/last few, random or every Nth scene to animate only some of them - the rest still render as stills.

### 🎞 Voice, SEO &amp; Render

![Render](media/en/render.webp)

Narration comes from G-Labs Voiceover or Voice Studio, or import a ready-made voiceover file. The **SEO** page suggests a title, description, tags and thumbnail ideas. The **Render** room has a timeline, music ducking, fades, video-to-voice fitting and burned-in subtitles; hit **Render Video**, **Render Slideshow** with pan/zoom effects, or **Export to CapCut**.

### 🧩 Storyboard

Start from a dialogue screenplay: the app extracts characters, locations and props, draws reference images for them (**Components**), breaks the script into shots (**Shot plan**), then generates consistent per-shot images and videos.
