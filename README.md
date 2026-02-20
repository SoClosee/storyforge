<div align="center">

# 🤖 StoryForge

**Autonomous YouTube video generation — from script to upload, zero manual steps**

[![Status](https://img.shields.io/badge/Status-Active_Development-brightgreen?style=flat-square)]()
[![Stack](https://img.shields.io/badge/Stack-Python_·_AI_Agents_·_n8n-blue?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Proprietary-red?style=flat-square)]()

</div>

---

## Overview

StoryForge is a fully autonomous system that generates, produces, and publishes YouTube videos end-to-end. It handles everything from topic research and script writing to voiceover generation, video assembly, thumbnail creation, and YouTube upload — with no human intervention required.

Designed to power faceless YouTube channels at scale.

## Pipeline

```
📋 Topic Research          AI-driven trending topic analysis
        ↓
✍️  Script Generation      Structured scripts with hooks & CTAs
        ↓
🎙️  Voice Synthesis        Multi-voice TTS with natural prosody
        ↓
🎨 Visual Assembly         Stock footage matching + motion graphics
        ↓
📝 Subtitle Rendering      Animated captions synced to audio
        ↓
🖼️  Thumbnail Generation   AI-generated thumbnails with text overlay
        ↓
📤 YouTube Upload           Metadata, tags, scheduling, playlists
        ↓
📊 Performance Tracking    View/engagement monitoring + feedback loop
```

## Key Capabilities

- **Fully Autonomous** — Set it and forget it. The system runs on schedule with no manual steps.
- **Multi-Language** — Native support for French and English content generation
- **AI Agent Orchestration** — Modular agent architecture where each step is handled by a specialized agent
- **Quality Controls** — Built-in validation at each pipeline stage with retry logic
- **n8n Integration** — Visual workflow orchestration for easy customization and monitoring
- **Scalable** — Run multiple channels simultaneously with independent configurations

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Orchestration | n8n, Python |
| Script AI | OpenAI GPT / Claude API |
| Voice | TTS engines (multi-provider) |
| Video | FFmpeg, Python (Pillow, MoviePy) |
| Thumbnails | AI image generation + compositing |
| Upload | YouTube Data API v3 |
| Monitoring | Custom dashboard, webhook alerts |

## Status

This project powers active YouTube channels. The public repository contains the system architecture and documentation.

**Roadmap:**
- [x] Core generation pipeline
- [x] Multi-language support (FR/EN)
- [x] n8n workflow integration
- [x] Auto-upload with scheduling
- [ ] A/B testing for thumbnails
- [ ] Audience analytics feedback loop
- [ ] Multi-platform support (TikTok, Shorts)

---

<div align="center">

Built by **[SoClose](https://github.com/SoClosee)** · Part of the **[SoClose](https://soclose.co)** ecosystem

</div>
