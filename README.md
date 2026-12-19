# mini-jarvis 🟠

> A tiny repo with a big "hey computer, do the thing" energy.

This repo hosts ready-to-use macOS and Windows builds of **cloned-jarvis** — a desktop sidekick that listens, looks, and helps you get stuff done without making you wrestle your own mouse.

## Hi, I'm Aayush 👋

I'm **aayushgurav** (GitHub: [@Aayushgurav20](https://github.com/Aayushgurav20) · Instagram: [@aayushgurav_](https://instagram.com/aayushgurav_)) — a dev-in-progress with a Tony Stark mindset: if an idea hits, sleep is optional (yes, even for 4 days). `mini-jarvis` is my little corner for sharing this Jarvis build so anyone can grab it and try it out.

## What is Jarvis?

Jarvis is a talk-to-your-computer desktop app. Hold a shortcut, speak like a human, and it can answer out loud, understand what's on your screen, and help with on-screen actions — all while keeping your own notes as the "second brain" it reads from.

Think: less clicking around, more "Jarvis, be a dear and handle this."

## Features (the good stuff)

- **Push-to-talk voice** — hold the talk shortcut and just say what you want.
- **Sees your screen** — can look at what's on your display when you ask (screen capture permission).
- **Points, draws, clicks & uses tools** — built to guide you on-screen, not just chat in a box.
- **Second-brain powered** — reads your notes (your context) so answers are grounded in *your* stuff.
- **Bring your own brain (model)** — works with Gemini, Claude, ChatGPT, or local models (Ollama / LM Studio).
- **Menu-bar vibe** — runs as a lightweight menu-bar style macOS app (no noisy dock presence).
- **Safety-first defaults** — risky actions are meant to stay gated/ask-first (don't give any bot the nuclear codes on day one).

## Peeked inside the DMG (REA receipts) 🔍

I popped open `cloned-jarvis_0.2.12_aarch64.dmg` with REA to see what we're actually shipping. Here's what the app declares/contains:

| REA finding | What it means |
|---|---|
| `cloned-jarvis.app` (v`0.2.12`, `com.erictech.jarvis.clone`) | The macOS app bundle + version/bundle id |
| `LSMinimumSystemVersion: 13.5`, `LSUIElement: true` | macOS 13.5+ menu-bar style app |
| Microphone + Speech Recognition permissions | It can listen and turn speech into text |
| Screen Capture permission | It can look at your screen when asked |
| Desktop / Documents / Downloads folder permissions | It can read files there when asked |
| `jarvis`, `jarvis-voice`, `jarvis-hands`, `jarvis-node` + `sidecar/agentrun.mjs`, `beats/` | Voice, on-screen "hands", a Node runtime, an agent sidecar, and bundled audio beats |

> Static inspection only — REA read the shipped artifact; it didn't run the app.

## What's in this repo

- `cloned-jarvis_0.2.12_aarch64.dmg` — the macOS (Apple Silicon / aarch64) installer image.
- `Jarvis-windows-x64-setup.exe` — the Windows (x64) installer.

## Install / Run (macOS)

1. Download `cloned-jarvis_0.2.12_aarch64.dmg` from this repo.
2. Open the DMG and drag **cloned-jarvis** into Applications.
3. Launch it, grant the permissions it asks for (mic/speech/screen/folders) *only if you're comfortable*.
4. Hook up your preferred model (Gemini / Claude / ChatGPT / local) and start talking.

> Tip: local models need vision + tool calling and a decent context window (32k+).

## Install / Run (Windows) 🪟

1. Download `Jarvis-windows-x64-setup.exe` from this repo.
2. Run the installer and follow the prompts.
3. Launch it, grant the permissions it asks for (mic/speech/screen/folders) *only if you're comfortable*.
4. Hook up your preferred model (Gemini / Claude / ChatGPT / local) and start talking.

> Tip: local models need vision + tool calling and a decent context window (32k+).

## A friendly heads-up

Jarvis can touch powerful stuff (screen, files, actions). Keep the safety defaults on, review what it wants to do, and only enable the spicy permissions when you mean it.

## Credits

- Built on the Jarvis / Roamies lineage (see the upstream cloned-jarvis project for full credits & license details).
- Packaged & shared here by [aayushgurav](https://github.com/Aayushgurav20).
- Inspired by the original Jarvis project by [EricTechPro](https://github.com/EricTechPro/jarvis).

---
*Made with curiosity, a bit of reverse-engineering, and zero intention of letting the robots win.* 🤖
