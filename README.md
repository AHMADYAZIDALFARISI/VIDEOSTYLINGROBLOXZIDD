<p align="center">
  <img
    src="./assets/branding/repository-banner.png"
    alt="Roblox Fantasy Adventure in Malang City"
    width="100%"
  />
</p>

# VIDEOSTYLINGROBLOXZIDD — AYASI STUDIO

Roblox-style 3D vertical story shorts generator skill suite (Three.js + Puppeteer + FFmpeg + Polyfork 3D Kits + Free TTS).

## Cara Install Skill

Cukup arahkan AI coding agent Anda (Antigravity / Claude Code / Codex / Cursor / OpenClaw) ke repo ini dan minta:

> "Install skill dari repo ini: `https://github.com/AHMADYAZIDALFARISI/VIDEOSTYLINGROBLOXZIDD`"

Atau salin seluruh isi folder `skill/` ke direktori skill agent Anda, lalu jalankan dengan meminta:

> "Buatkan saya video Roblox story short"

Saat pertama kali dijalankan, agent akan otomatis membantu melakukan setup lengkap (Node.js, Three.js, Puppeteer, FFmpeg, template workspace, dan render uji coba) hingga siap membuat video dari ide cerita, naskah, voice-over, preview stills, sampai render MP4 penuh.

## Struktur Repo

- `assets/branding/` — Identitas visual resmi repository (`repository-banner.png` 3:1 dan `social-preview.jpg` 1280×640)
- `skill/SKILL.md` — Alur kerja otomatis lengkap (Setup → Ide Cerita → Naskah → Voice → Plan → Build & Stills → Render MP4)
- `skill/script.md`, `skill/look.md`, `skill/api.md`, `skill/examples.md` — Panduan penulisan cerita, sinematografi, dan API engine 3D
- `skill/template/` — Engine render Three.js (`lib/blocky/`), `setup.mjs`, `voice.mjs`, `render.mjs`, `pf.mjs`, audio, font, tekstur, dan installer Node.js (`install/node.sh`, `install/node.ps1`)
