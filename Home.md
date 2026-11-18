# 🎧 LocalSoundsAPI Wiki

**A portable AI audio studio for Windows that runs entirely on your own machine.** Clone voices, narrate scripts, generate music with vocals and sound effects, transcribe, and turn it all into subtitled videos, from a web UI or a local REST API.

![Kokoro narrating while Stable Audio renders a thunderstorm, side by side](images/hero.gif)

> **Latest: [v1.2.1](https://github.com/aivrar/LocalSoundsAPI/releases/tag/v1.2.1).** Different engines run **at the same time**, every panel has a **live progress bar** with ETA, and Fish Speech keeps its models loaded for faster multi-chunk jobs. See [[Concurrency & Progress|Concurrency-and-Progress]].

## Start here

1. **[[Installation]]**: double-click `install.bat`; no admin rights or system Python needed.
2. **[[Getting Started|Getting-Started]]**: your first generation in about five minutes.
3. **[[Launcher]]**: start servers on each GPU and download models.

## The engines

| | Engine | What it does | Listen |
|---|---|---|---|
| <img src="images/xtts.png" width="220"> | **[[XTTS-v2 Voice Cloning\|XTTS-Voice-Cloning]]** | Clone any voice from ~10 s of audio, 17 languages, 58 built-in speakers | [▶ sample](samples/xtts-cloned.mp3) |
| <img src="images/fish.png" width="220"> | **[[Fish Speech\|Fish-Speech]]** | Highest-quality voice cloning for final takes | [▶ sample](samples/fish-cloned.mp3) |
| <img src="images/kokoro.png" width="220"> | **[[Kokoro TTS\|Kokoro-TTS]]** | Tiny and very fast: 54 voices, 9 languages, works on CPU | [▶ sample](samples/kokoro-af_heart.mp3) |
| <img src="images/stable-audio.png" width="220"> | **[[Stable Audio\|Stable-Audio]]** | Sound effects, ambiences and instrumentals up to 47 s, ranked by CLAP | [▶ sample](samples/stable-audio-thunderstorm.mp3) |
| <img src="images/ace-step.png" width="220"> | **[[ACE-Step Music\|ACE-Step-Music]]** | Full songs **with sung lyrics** from a style tag + `[verse]`/`[chorus]` | [▶ sample](samples/ace-step-indie-pop.mp3) |
| <img src="images/upload-transcribe.png" width="220"> | **[[Upload & Transcribe\|Upload-and-Transcribe]]** | Add cloning voices; Whisper transcribes and checks every generated chunk | |
| <img src="images/video-production.png" width="220"> | **[[Video Production\|Video-Production]]** | Audio + images → subtitled video, 720p to 4K, vertical or transparent | |
| <img src="images/chatbot.png" width="220"> | **[[Chatbot]]** | Local LLM, LM Studio or OpenRouter writes scripts and lyrics, then sends them to any engine | |

*Every sample was generated with this app, using the settings shown on that engine's page. The cloned samples use a synthetic reference voice, and every speech sample passed the app's Whisper verification.*

## For developers

- **[[API Reference|API-Reference]]**: every UI action is a JSON call. The **API Payload** button on each panel shows the exact request.
- **[[Concurrency & Progress|Concurrency-and-Progress]]**: `/job_status`, `503 Busy` with `Retry-After`, per-client cancel.

## Help

- **[[Troubleshooting & FAQ|Troubleshooting-and-FAQ]]**
- 📘 [Full PDF manual](https://github.com/aivrar/LocalSoundsAPI/blob/main/manual/LocalSoundsAPI_Manual.pdf)
- 🐞 [Report a bug](https://github.com/aivrar/LocalSoundsAPI/issues/new?template=bug_report.md) · 💡 [Request a feature](https://github.com/aivrar/LocalSoundsAPI/issues)
