<div align="center">

<!-- studio family tabs -->
[![YuE2 Studio](https://img.shields.io/badge/YuE2_Studio-songs_with_a_score-3f3f46?style=for-the-badge)](https://github.com/timoncool/YuE2-Studio) [![MiniMax Music3 Studio](https://img.shields.io/badge/MiniMax_Music3_Studio-full--length_tracks-ec4899?style=for-the-badge)](https://github.com/timoncool/MiniMax-Music3-Studio) [![ACE-Step Studio](https://img.shields.io/badge/ACE--Step_Studio-Suno_at_home-3f3f46?style=for-the-badge)](https://github.com/timoncool/ACE-Step-Studio)

<img src="docs/logo.png" alt="" width="112" height="112" />

# MiniMax Music3 Studio

**Development has moved to YuE2 Studio. Updates for the native MiniMax Music 3 engine now ship there. This standalone studio has reached its final release.**

[Download YuE2 Studio 5.0](https://github.com/timoncool/YuE2-Studio/releases/tag/v5.0.0) · [Library migration guide](https://github.com/timoncool/YuE2-Studio/blob/v5.0.0/README.md#bring-your-ace-step-or-minimax-library-into-yue2) · [Previous MiniMax Music3 Studio releases](https://github.com/timoncool/MiniMax-Music3-Studio/releases)

In YuE2, open **Library → Import → ACE-Step or MiniMax library**. Select your MiniMax Music3 Studio installation from the list. If it is missing, use **Choose old Studio folder** to open the folder containing `library.sqlite`. For a portable copy, this is usually the `data` folder beside the old app. Review the songs and playlists, then select **Copy library into YuE2**. Your original files stay in place.

Open an imported song in **Library** to play it. To make another track, select **MiniMax Music3 → minimaxmusic.cpp** in **Create**, install the engine or model if prompted, and choose your model. Please report engine and migration issues in the [YuE2 Studio issue tracker](https://github.com/timoncool/YuE2-Studio/issues).

**Full-length AI music on your own GPU. One executable — no Python, no Node.js, no launcher.**

[![Project page](https://img.shields.io/badge/🌐_Project_page-timoncool.github.io-7c3aed?style=for-the-badge)](https://timoncool.github.io/MiniMax-Music3-Studio/)
[![Legacy Windows downloads](https://img.shields.io/badge/Legacy_downloads-Windows_x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/timoncool/MiniMax-Music3-Studio/releases)
[![Donate](https://img.shields.io/badge/💖_Support-Donate-ff69b4?style=for-the-badge)](DONATE.md)

[![Stars](https://img.shields.io/github/stars/timoncool/MiniMax-Music3-Studio?style=flat-square&logo=github)](https://github.com/timoncool/MiniMax-Music3-Studio/stargazers)
[![License](https://img.shields.io/github/license/timoncool/MiniMax-Music3-Studio?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/timoncool/MiniMax-Music3-Studio?style=flat-square)](https://github.com/timoncool/MiniMax-Music3-Studio/commits/main)
[![Legacy issues](https://img.shields.io/github/issues/timoncool/MiniMax-Music3-Studio?style=flat-square&label=Legacy%20issues)](https://github.com/timoncool/MiniMax-Music3-Studio/issues)

[![Rust](https://img.shields.io/badge/Rust-native_service-000000?style=flat-square&logo=rust&logoColor=white)](#architecture)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white)](#architecture)
[![C%2B%2B](https://img.shields.io/badge/minimaxmusic.cpp-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)](#architecture)
[![Windows](https://img.shields.io/badge/Windows-10%2F11_x64-0078D6?style=flat-square&logo=windows&logoColor=white)](#models)

**English** · [Русский](https://timoncool.github.io/MiniMax-Music3-Studio/ru.html) · [中文](https://timoncool.github.io/MiniMax-Music3-Studio/zh.html) · [日本語](https://timoncool.github.io/MiniMax-Music3-Studio/ja.html) · [한국어](https://timoncool.github.io/MiniMax-Music3-Studio/ko.html)

![MiniMax Music3 Studio](docs/screenshots/en-01-create.png)

</div>

A Windows desktop studio for **MiniMax Music3**. Write a caption and lyrics, generate a
full-length track on your own GPU, and keep everything — audio, settings and the exact
request that produced it — in a local library.

One executable. No Python, no Node.js, no launcher script, nothing phoning home unless you
ask it to.

## For AI agents

Given this repository, an agent can set everything up and drive the studio by itself:

1. Install the studio from the [latest release](https://github.com/timoncool/MiniMax-Music3-Studio/releases/latest) and start it.
2. Connect to its MCP server at `http://127.0.0.1:8765/mcp`:
   `claude mcp add --transport http minimax-studio http://127.0.0.1:8765/mcp`
3. Read the skill it serves (resource `studio://skill`, prompt `studio`), the same text as
   [docs/mcp-skill.md](docs/mcp-skill.md), and start with the tool `studio_status`.

[llms.txt](llms.txt) says the same for tools that look for it. To keep the skill in Claude
Code, save [docs/mcp-skill.md](docs/mcp-skill.md) as `~/.claude/skills/minimax-music3-studio/SKILL.md`.

## What you can do

- **A player of its own** — a ten-band equalizer on Winamp's frequencies with its presets,
  your own and .EQF files; a MilkDrop visualiser with hundreds of presets or a spectrum in ten
  looks, over the studio, fullscreen or in its own window; and a Winamp mode that turns the whole
  window into a skinned Winamp 2 whose windows move apart, dock and resize — the original skin
  and ten more included, sharp at any scale, the Winamp Skin Museum one click away,
  Ctrl+M to switch. The song, its place and the equalizer carry over both ways.
- **Save as, and a Files panel** — songs, stems, MIDI, lyric sheets, scores and videos are
  saved where you say, in Windows' own Save dialog, and the Files panel shows each save.
- **A proxy for the whole studio** — HTTP, HTTPS, SOCKS5 or SOCKS4, with a login: model
  downloads, Hugging Face, OpenRouter and updates go through it.
- **Generate music locally** with the complete Music3 component set: caption, lyrics,
  duration, DiT steps, LM CFG and top-k, DiT CFG, separate DiT and LM seeds,
  several songs per prompt and several variations per song, lossless FLAC or MP3.
- **Reproduce any track exactly.** Every generation stores its request and its audio codes,
  so a track can be re-rendered deterministically, or re-rendered with different steps,
  seed or output format.
- **Word-level karaoke** — enhanced LRC with a timestamp on every word, aligned by
  Parakeet, CrisperWhisper 2.0 turbo (in audio.cpp) or a cloud model. Your lyrics are kept; only the timing is borrowed.
- **Karaoke video** written with the bundled ffmpeg, hardware-encoded when the machine can
  and software-encoded when it cannot.
- **A writing assistant** for captions and lyrics, from a local GGUF model or OpenRouter,
  following MiniMax's own published prompting skill. Lyrics you wrote yourself get their
  section tags with one button, the words exactly as you wrote them.
- **Cover art from templates** — write the look once with `{title}`, `{style}` and
  `{excerpt}`, and the track fills the rest in.
- **Manage your library** — search, playlists, favourites, rename, import your own audio,
  export tracks, edit audio in the built-in editor.
- **Watch what generation costs** — live GPU load, VRAM, temperature, power draw, RAM and
  engine memory, in the sidebar or in a pop-out panel.
- **Add cloud capabilities when you want them.** Speech-to-text, a caption/lyrics
  assistant, cover art and cloud music can each independently use OpenRouter, chosen from
  the live model catalog. Local stays the default.
- **Split a finished track into six stems** — drums, bass, other, vocals, guitar and
  piano — with HT-Demucs on the GPU, or on the CPU when you prefer. The model is an
  optional download like everything else.
- **Restore a track after compression** — Apollo removes the artefacts of MP3 compression
  from a song or any audio file and gives 44.1 kHz in the source's channels, as a new track
  beside it, in the audio.cpp server.
- **Any track to MIDI** — a song, a stem or a processed take becomes multi-instrument MIDI
  (34 instrument groups and drums) with MuScriptor on the GPU, in the audio.cpp server.
  A piano roll fills in while it listens; play it against the original, mute or solo
  an instrument, save the .mid. Downloaded the first time it is used.
- **Every result is a track** — stems, a processed take, a re-render and a cover land in
  the library as tracks of their own, each linked to the one it was made from and keeping
  the settings it was made with.
- **Export files that carry their own data** — title, artist, album, genre, tempo, the
  lyrics and the cover art go into a FLAC's Vorbis comments and an MP3's ID3v2.4.
- **Choose your own quality/VRAM trade-off** in the model manager. Nothing downloads by
  itself.
- **LoRA** — LoRA and LoKr for the language model (the composition) and for the DiT (the
  sound), each with its own strength, picked in the create form. The engine reads PEFT,
  LyCORIS, diffusers and ComfyUI files. A catalogue of ready ones with their authors
  credited, and a search on Hugging Face that downloads what you pick.
- **Train your own LoRA** — an optional tab on the LoRA page: songs of one artist or
  style become a language-model LoRA on your own card, with HOT-Step's `mm3-lm-train` and
  its HOT-PiZZA recipe. Every setting is editable. Datasets move between this studio and
  YuE2 Studio as a folder, and each saved checkpoint goes into the LoRA library in one
  click.
  - **A three-step wizard** — drop a folder of songs, check them, train. Albums with a
    cue sheet are cut into songs; titles and artists come from the tags, the file name and
    the folders.
  - **Preparation on its own** — lyrics come from the lyric databases players use (LRCLIB,
    QQ Music, Kugou), word for word; only a song none of them knows has its vocals
    separated and is heard by CrisperWhisper, with Whisper's usual hallucinations filtered out. The
    assistant lays the lyrics out in sections. MOSS-Music listens to every song and writes
    its structured caption, with the tempo and key measured on the card by Beat This! and
    S-KEY.
  - **Every song shows where it is** — lyrics and captions appear as each song is done,
    one model on the card at a time, each loaded once for the whole batch. A song that
    failed or was stopped has a button that finishes just that song.
  - **Picks up after a restart** — each song keeps what it has; a preparation cut off by a
    crash or a restart carries on by itself and redoes nothing.
  - **Stop by steps or by epochs** — a fixed number of steps, or a number of passes over
    the songs.
  - **A trigger word from the start** — every dataset gets a rare word made from its name,
    which you can change.
  - **Train further** — a finished LoRA-method run goes on from where it stopped: set a
    higher step count and the loss chart and the checkpoints continue instead of starting
    over. (PiSSA and HOT-PiZZA runs cannot: the trainer does not keep the frozen factors
    they are measured against.)
- **Audio processing** — noise reduction, the Spectral Lifter, a vocal naturaliser, your
  own VST3 plugins in a chain, and mastering to a reference track. Compare before and
  after while it plays, then keep the result as a version of the track or throw it away.
- **The sound as the model made it** — the engine renders 32-bit float and the studio encodes
  it once, changing nothing on the way: lossless 24-bit FLAC by default (libFLAC, the reference
  encoder), MP3 with LAME when you choose it. Normalisation is a stage under Process, after
  mastering, never part of generation.
- **Fewer steps, same sharpness** — below 30 DiT steps the engine raises the flow shift by
  itself (`29/(steps-1)`), so a fast render keeps its detail.
- **A cover for every track** — a track without one wears a free (CC0) Wikimedia Commons
  photograph that fits the genres, moods and instruments of its style, a pattern in one of 21
  DiceBear styles, or a cover OpenRouter generates for every new track. It is chosen by the
  track's seed, so it stays the same, a stem wears its song's, and it is written into the
  track's tags, so players show it after the download.
- **One picture window** — for a cover, and for the background and centre of a music video:
  Commons photographs by search starting from the scenes a style calls up, clips free of
  copyright for a background, the track's pattern in any style, generation through
  OpenRouter, or a file of your own. No keys, no stock-site accounts.
- **Music videos** — a visualiser video of any track in 16:9, 9:16 or 1:1, with karaoke
  lyrics, text layers and effects, rendered to MP4 on your machine.
- **Activity** — a log in the sidebar of every change a connected agent makes and every
  message the studio shows.
- **Likes, sorting and stems in order** — a like is kept with the song for every window and
  agent, every list sorts by date, title or length, and a song's stems fold under it.
- **The prompt checked while you write it** — the length counted by the engine's own tokenizer
  against its 5000-token limit, lyrics lines whose words follow a section tag and would never be
  sung, and a caption that does not say who sings.
- **Around every song** — a note of your own on each song, its parameters sent back to the form,
  shown as JSON or saved to a file; the engine's stage, step and time left on the card while it
  renders; video export from 1080p to 240p with AAC from 128 to 320 kbps; quitting while a song is
  made asks first, and a song the studio was closed on starts again; karaoke can recognise words
  with Parakeet Ultra, Moondream's fine-tune of Parakeet.

## Compose and edit MIDI

The embedded Signal editor has multiple tracks, instruments, drums, MIDI keyboard recording, tempo changes, editable chord symbols and section markers. Save a new composition as MIDI and rendered audio in the library, or update an existing track’s MIDI. SoundFonts are bundled locally; the editor sends no analytics.

## Screenshots

![The MIDI editor: chords, sections and notes](docs/screenshots/en-17-midi-editor.png)

![The prompt checked as you write: token budget, words the engine drops, the singer's gender](docs/screenshots/en-18-prompt-check.png)

| | |
|---|---|
| ![The equalizer and MilkDrop](docs/screenshots/en-14-listen.png) | ![The Winamp mode](docs/screenshots/en-15-winamp.png) |
| The equalizer with its curve and MilkDrop over the studio, as the song plays | The whole window as Winamp 2: equalizer, playlist and MilkDrop, skinned |
| ![Any track to MIDI](docs/screenshots/en-10-midi.png) | ![Your own LoRA](docs/screenshots/en-09-training.png) |
| Any track to MIDI — a piano roll of every instrument, played against the original | Your own LoRA trained on the card — the loss as it learns, a checkpoint every 100 steps |
| ![A dataset](docs/screenshots/en-08-dataset.png) | ![LoRA catalogue](docs/screenshots/en-07-lora.png) |
| A dataset — lyrics found, the caption written by ear, tempo and key measured | The LoRA catalogue — styles, artists and sound, downloaded in one pass |
| ![Audio processing](docs/screenshots/en-11-processing.png) | ![Agent over MCP](docs/screenshots/en-12-agent.png) |
| Audio processing — noise reduction, Spectral Lifter, VST3, mastering to a reference | An agent over MCP — the address and the lines for Claude Code and other clients |
| ![Tracks made by tools](docs/screenshots/en-13-derived.png) | ![Writing a track](docs/screenshots/en-01-create.png) |
| Tracks made by tools stay in the library, linked to their original | Writing a track — the caption as a document, every parameter a slider |
| ![A finished track](docs/screenshots/en-02-player.png) | ![Studio tools](docs/screenshots/en-03-tools.png) |
| A finished track — cover, timed lyrics, the request that made it | Studio tools — six-stem separation on the GPU, transcription, editor |
| ![Models](docs/screenshots/en-04-models.png) | ![Providers](docs/screenshots/en-05-providers.png) |
| Model sets — one quantisation per role, switchable once installed | Every capability runs where you say, local or OpenRouter |
| ![Cover art](docs/screenshots/en-06-cover.png) | |
| Cover art — large preview, prompt templates filled from the track | |

The same screens are in the interface language you read: [Русский](https://timoncool.github.io/MiniMax-Music3-Studio/ru.html),
[中文](https://timoncool.github.io/MiniMax-Music3-Studio/zh.html), [日本語](https://timoncool.github.io/MiniMax-Music3-Studio/ja.html),
[한국어](https://timoncool.github.io/MiniMax-Music3-Studio/ko.html) — on the project page, or in
[docs/screenshots](docs/screenshots).

## Community reviews

**Made a review or tutorial of MiniMax Music3 Studio?** Put a link to the project in the description — we feature the best ones on the [site](https://timoncool.github.io/MiniMax-Music3-Studio/) and here. Send yours through [Issues](https://github.com/timoncool/MiniMax-Music3-Studio/issues).

## What it needs

Windows 10/11 x64 and an NVIDIA card **from the GTX 900 series on**. The studio ships two
CUDA builds of the engine and picks the one your card and driver run: CUDA 13 for Turing
and newer (GTX 16, RTX 20–50, Tesla T4, A100, RTX A-series, L4/L40, H100) with driver 580
or newer, CUDA 12 for Maxwell, Pascal and Volta (GTX 900/1000, Titan X/Xp/V, Tesla M40,
P40, P100, V100) and for any card on a driver from 525 to 579. Both carry compiled code for
every one of those architectures, so nothing is left for the driver to compile.

Training a LoRA is optional and needs an NVIDIA RTX 30-series card or newer with 22 GB of
VRAM (an RTX 3090, 4090 or 5090) and about 10.5 GB more disk for the trainer and its
weights, downloaded only when you open training. Describing songs by ear needs about
12 GB of VRAM and 10 GB more disk for MOSS-Music; without it the captions are written by
hand.

**If the installer stops on WebView2.** The studio's window runs on Microsoft Edge WebView2,
and the installer fetches it when Windows lacks it. On a blocked or unsteady connection, or on
Windows 10 builds that refuse Microsoft's small bootstrapper (error 0x80040902), that fetch
fails and the installer says so. Install WebView2 from Microsoft's standalone installer,
[Evergreen Standalone x64](https://go.microsoft.com/fwlink/p/?LinkId=2124701), then run the
studio's installer again.

### Linux (experimental)

The .deb and the AppImage for Linux x86-64 are **experimental**. They come from the same code with the
Linux build of the same engine (Vulkan, and the processor), but the author works on Windows and has not
run them on a real Linux desktop. **If you live on Linux, it would be great if you polished them and sent
the fixes back as a pull request.** The studio keeps its data in `~/.local/share/minimax-music3-studio`
(`$XDG_DATA_HOME`).

## How fast is it

How long a 3-minute song takes, by graphics card (averages from MiniMax Music3 Studio installations over 30 days,
version 3.8, loading the models included). MiniMax Music 3 is the heaviest of the three models.

| Your graphics card | A 3-minute song | Speed |
|---|---|---|
| NVIDIA, 24 GB or more | about 7 minutes | 0.45× of real time |
| NVIDIA, 16 GB | about 8 minutes | 0.4× |
| NVIDIA, 12 GB | about 15 minutes | 0.2× |
| Apple silicon, 24 GB or more | about 30 minutes | 0.1× |
| NVIDIA, 8 GB or less | about 45 minutes | 0.07× |
| No graphics card (processor) | about 2.5 hours | 0.02× |

On our machine (RTX 4090, the Q8_0 set): a 30-second song in 33 s; with the models kept loaded the second song takes
28 s.

## What runs where

| Part | NVIDIA | AMD, Intel | No graphics card |
| --- | --- | --- | --- |
| Making songs · minimaxmusic.cpp | CUDA | Vulkan | processor |
| Training a LoRA · music-train | CUDA | not available | not available |
| Style by ear · MOSS-Music | CUDA | processor | processor |
| Tempo and key · Beat This!, S-KEY | processor | processor | processor |
| Stems · HT-Demucs | CUDA | Vulkan | processor |
| Stems · Mel-Band RoFormer | CUDA | Vulkan | processor |
| Restore after compression · Apollo | CUDA | Vulkan | processor |
| Karaoke timing · Parakeet | CUDA | Vulkan | processor |
| Karaoke timing · CrisperWhisper | CUDA | Vulkan | processor |
| Writing assistant · llama.cpp | CUDA | Vulkan | processor |
| Audio to MIDI · MuScriptor | CUDA | processor | processor |

**The paths for AMD and Intel cards (Vulkan) and work on the processor are
experimental:** they exist for computers where the studio would not run at all otherwise.
The main, tested path is an NVIDIA card.

- Training needs an NVIDIA card with 22 GB of video memory or more. The trainer has no other
  path, and on the processor one run would take days, so on any other machine the studio
  does not offer the training files.
- On AMD and Intel cards HT-Demucs separates the stems through Vulkan in the audio.cpp server and
  Mel-Band RoFormer through its Vulkan build; MuScriptor (audio to MIDI) runs on the processor there.
- Karaoke's Parakeet runs on transcribe.cpp, the engine Dub Studio and Speech Studio use: its
  CUDA build on an NVIDIA card with a CUDA 13 driver (on Linux when the system has CUDA 13's
  cuBLAS), its Vulkan build on any other card, its processor build without one; on a Mac, Metal
  on Apple silicon and the processor on Intel. The tempo and key models run on the processor, in about 4.5
  seconds a three-minute song.
- "Auto" in a device choice takes the card when its runtime is installed, and the processor
  otherwise. The same table is in the studio, under Settings → Models.

## Drive it from an agent (MCP)

While the studio is open it serves MCP at `http://127.0.0.1:8765/mcp`: an agent such as
Claude Code, Claude Desktop or Cursor does everything the page does, through the same code -
songs, the library, covers, stems, MIDI, karaoke, processing, video clips, the player, LoRA, and a
LoRA from a folder of songs end to end - and sees and works the window itself: a
screenshot, its controls, clicks and typing. 162 tools, grouped by area. MiniMax's own
caption rules and reference captions come with the server, so the agent writes the
captions, lyrics and lyric layouts itself instead of the studio's small assistant.

With **Agent (MCP)** chosen as the writing assistant (Settings, Models), the connected agent
also answers the studio's own write buttons and dataset preparation. Settings, **Agent
(MCP)** shows whether an agent is connected and what to paste into the client.

```bash
claude mcp add --transport http minimax-studio http://127.0.0.1:8765/mcp
```

[docs/mcp-skill.md](docs/mcp-skill.md) is the skill an agent reads: every tool, what the
model expects, and step-by-step recipes.

## Models

A runnable Music3 installation is always five components: language model, RVQ depth
decoder, condition encoder, DiT and vocoder.

| Your GPU | Recommended profile | Download |
| --- | --- | --- |
| 30 GB VRAM and above | Full Native — BF16 / BF16 / F32 | 28.6 GB |
| 15 GB and above | Quality — Q8_0 | 12.8 GB |
| 11.5 GB and above | Balanced — Q6_K / Q8_0 / Q5_K_M | 9.8 GB |
| 9.5 GB and above | Light — Q4_K_M / Q4_K_M / Q4_K_S | 7.7 GB |
| 8 GB cards | Minimal — Q3_K_M | 6.5 GB |

The studio detects your GPU and preselects the profile it can actually run, but the
download is always your decision. Every component is checksum-verified against a pinned
Hugging Face revision and downloads resume where they stopped.

Every profile is the same five roles at a different quantisation. The heavier sets — Q5
and up, and the original BF16/F32 weights — come from
[Serveurperso/MiniMax-Music3-GGUF](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF);
the lighter ones that let the studio fit an 8 GB card — Q4 and below, plus the two FP4
formats — come from [scragnog/MiniMax-Music3-GGUF](https://huggingface.co/scragnog/MiniMax-Music3-GGUF).
Both repositories are pinned to a fixed revision.

The files are written to, and can be dropped into by hand at:

- **Installed:** `%LOCALAPPDATA%\MiniMax Music3 Studio\models\minimaxmusic-cpp\`
- **Portable:** `<the folder you unzipped>\data\models\minimaxmusic-cpp\`

Filenames must match the catalogue exactly. The studio checks each file's size and SHA-256,
so a file you place by hand is recognised as already installed and never re-downloaded.

<details>
<summary><b>Model zoo — every file, with direct download links</b></summary>

Only the profile that matches your GPU is downloaded automatically; the rest are here for
manual placement or for building a custom mix role-by-role in the model manager.

**Language model (writes the audio-token stream)**

| File | Size | Used by | Source |
| --- | --- | --- | --- |
| [`MiniMax-Music3-language_model-BF16.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-language_model-BF16.gguf) | 17.17 GB | Full native | Serveurperso |
| [`MiniMax-Music3-language_model-Q8_0.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-language_model-Q8_0.gguf) | 9.13 GB | Quality | Serveurperso |
| [`MiniMax-Music3-language_model-Q6_K.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-language_model-Q6_K.gguf) | 7.05 GB | Balanced | Serveurperso |
| [`MiniMax-Music3-language_model-Q5_K_M.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-language_model-Q5_K_M.gguf) | 6.28 GB | Custom | Serveurperso |
| [`mm3-lm-Q4_K_M.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-lm-Q4_K_M.gguf) | 5.51 GB | Light | scragnog |
| [`mm3-lm-Q4_K_S.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-lm-Q4_K_S.gguf) | 5.29 GB | Custom | scragnog |
| [`mm3-lm-Q3_K_M.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-lm-Q3_K_M.gguf) | 4.59 GB | Minimal | scragnog |
| [`mm3-lm-MXFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-lm-MXFP4.gguf) | 5.44 GB | Custom (FP4) | scragnog |
| [`mm3-lm-NVFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-lm-NVFP4.gguf) | 5.66 GB | Custom (Blackwell FP4) | scragnog |

**DiT / transformer (the diffusion generator)**

| File | Size | Used by | Source |
| --- | --- | --- | --- |
| [`MiniMax-Music3-transformer-F32.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-transformer-F32.gguf) | 9.73 GB | Full native | Serveurperso |
| [`MiniMax-Music3-transformer-Q8_0.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-transformer-Q8_0.gguf) | 2.60 GB | Quality | Serveurperso |
| [`MiniMax-Music3-transformer-Q6_K.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-transformer-Q6_K.gguf) | 2.01 GB | Custom | Serveurperso |
| [`MiniMax-Music3-transformer-Q5_K_M.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-transformer-Q5_K_M.gguf) | 1.69 GB | Balanced | Serveurperso |
| [`MiniMax-Music3-transformer-Q4_K_M.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-transformer-Q4_K_M.gguf) | 1.39 GB | Custom | Serveurperso |
| [`mm3-dit-Q4_K_S.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-dit-Q4_K_S.gguf) | 1.39 GB | Light | scragnog |
| [`mm3-dit-Q3_K_M.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-dit-Q3_K_M.gguf) | 1.14 GB | Minimal | scragnog |
| [`mm3-dit-MXFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-dit-MXFP4.gguf) | 1.31 GB | Custom (FP4) | scragnog |
| [`mm3-dit-NVFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-dit-NVFP4.gguf) | 1.38 GB | Custom (Blackwell FP4) | scragnog |

**RVQ depth decoder**

| File | Size | Used by | Source |
| --- | --- | --- | --- |
| [`MiniMax-Music3-rvq_depth_decoder-BF16.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-rvq_depth_decoder-BF16.gguf) | 1.29 GB | Full native | Serveurperso |
| [`MiniMax-Music3-rvq_depth_decoder-Q8_0.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-rvq_depth_decoder-Q8_0.gguf) | 687 MB | Quality / Balanced | Serveurperso |
| [`mm3-depth-Q6_K.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-depth-Q6_K.gguf) | 530 MB | Custom | scragnog |
| [`mm3-depth-Q5_K_M.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-depth-Q5_K_M.gguf) | 466 MB | Custom | scragnog |
| [`mm3-depth-Q4_K_M.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-depth-Q4_K_M.gguf) | 405 MB | Light / Minimal | scragnog |
| [`mm3-depth-MXFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-depth-MXFP4.gguf) | 384 MB | Custom (FP4) | scragnog |
| [`mm3-depth-NVFP4.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/6781ce79b21beb7413f6b2358cd4adb355217c3d/mm3-depth-NVFP4.gguf) | 401 MB | Custom (Blackwell FP4) | scragnog |

**Condition encoder** and **vocoder** — the same file in every profile:

| File | Size | Used by | Source |
| --- | --- | --- | --- |
| [`MiniMax-Music3-condition_encoder-F32.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-condition_encoder-F32.gguf) | 101 MB | every profile | Serveurperso |
| [`MiniMax-Music3-vocoder-F32.gguf`](https://huggingface.co/Serveurperso/MiniMax-Music3-GGUF/resolve/9cdffedb54de2509ae55a6831a677645fb353a7d/MiniMax-Music3-vocoder-F32.gguf) | 306 MB | every profile | Serveurperso |

</details>

### Everything else the studio downloads

Each part is downloaded when you first use it, and each file can be downloaded by hand
and put into the studio's data folder — `<the folder you unzipped>\data\` for the
portable build, `%LOCALAPPDATA%\MiniMax Music3 Studio\` for the installed one. A file with
the exact name in the listed folder is recognised and not downloaded again.

<details>
<summary><b>Training, listening, lyrics, stems and the assistant — direct links</b></summary>

**Training a LoRA** — [scragnog/MiniMax-Music3-GGUF](https://huggingface.co/scragnog/MiniMax-Music3-GGUF), pinned to `3bc27a9`

| File | What for | Size | Put in the data folder |
| --- | --- | --- | --- |
| [`mm3-lm-q8_0.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/3bc27a90ab1b182a692744f46be18385098293c7/mm3-lm-q8_0.gguf) | the language model the LoRA is trained on | 9.13 GB | `training\models\` |
| [`mm3-depth-f16.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/3bc27a90ab1b182a692744f46be18385098293c7/mm3-depth-f16.gguf) | depth decoder, the acoustic loss | 1.29 GB | `training\models\` |
| [`mm3-rvq-53kpooled-f32.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/3bc27a90ab1b182a692744f46be18385098293c7/mm3-rvq-53kpooled-f32.gguf) | RVQ encoder | 676 MB | `training\models\` |
| [`mm3-enc-f16.gguf`](https://huggingface.co/scragnog/MiniMax-Music3-GGUF/resolve/3bc27a90ab1b182a692744f46be18385098293c7/mm3-enc-f16.gguf) | audio encoder | 89 MB | `training\models\` |

**Describing songs by ear** (optional)

| File | What for | Size | Put in the data folder |
| --- | --- | --- | --- |
| [`moss-aud-f16.gguf`](https://huggingface.co/scragnog/MOSS-Music-8B-Instruct-GGUF/resolve/main/moss-aud-f16.gguf) | MOSS-Music-8B, the ear | 1.61 GB | `training\models\moss\` |
| [`moss-lm-q8_0.gguf`](https://huggingface.co/scragnog/MOSS-Music-8B-Instruct-GGUF/resolve/main/moss-lm-q8_0.gguf) | MOSS-Music-8B, the words | 8.11 GB | `training\models\moss\` |
| [`beat_this.onnx`](https://github.com/mosynthkey/beat_this_cpp/raw/main/onnx/beat_this.onnx) | Beat This!, the tempo | 79 MB | `training\models\audio-facts\` |
| [`skey.onnx`](https://huggingface.co/aaatmy/skey-onnx/resolve/main/skey.onnx) | S-KEY, the key | 0.3 MB | `training\models\audio-facts\` |

**Lyrics by ear** — only for songs no lyric database knows; pick one recogniser

| Files | What for | Size | Put in the data folder |
| --- | --- | --- | --- |
| [CrisperWhisper2.0_turbo](https://huggingface.co/nyralabs/CrisperWhisper2.0_turbo/tree/de0369c8a68025b7f6e86387b6eb5a3b369787c8): every file of the repository | CrisperWhisper 2.0 turbo, in audio.cpp's server | 1.6 GB | `karaoke\models\crisperwhisper2-turbo\` |
| [`parakeet-tdt-0.6b-v3-Q8_0.gguf`](https://huggingface.co/handy-computer/parakeet-tdt-0.6b-v3-gguf/resolve/d8d8c32cb2017c57e5307767343e97870f8a7f53/parakeet-tdt-0.6b-v3-Q8_0.gguf) | Parakeet TDT v3, European languages | 0.7 GB | `karaoke\models\asr-gguf-parakeet-v3\` |
| [`parakeet-ultra-Q8_0.gguf`](https://huggingface.co/handy-computer/parakeet-ultra-gguf/resolve/a1539be1b849ea7463b88343e5277b373d0c4ea9/parakeet-ultra-Q8_0.gguf) | Parakeet Ultra, fewer wrong words in Russian and in noise | 0.7 GB | `karaoke\models\asr-gguf-parakeet-ultra\` |
| [`transcribe_engine.dll`](https://github.com/timoncool/transcribe.cpp/releases/download/engine-0.1.3/transcribe_engine.dll) (CUDA), [`transcribe_engine-vulkan.dll`](https://github.com/timoncool/transcribe.cpp/releases/download/engine-0.1.3/transcribe_engine-vulkan.dll), [`transcribe_engine-cpu.dll`](https://github.com/timoncool/transcribe.cpp/releases/download/engine-0.1.3/transcribe_engine-cpu.dll) | transcribe.cpp, the engine Parakeet runs on: one build, the one for your card | 3.7-145 MB | `karaoke\models\transcribe-engine\`, `transcribe-engine-vulkan\`, `transcribe-engine-cpu\`, each as `transcribe_engine.dll` |

**Stems and vocals for recognition**

| File | What for | Size | Put in the data folder |
| --- | --- | --- | --- |
| [`htdemucs_6s_fp16weights.onnx`](https://huggingface.co/StemSplitio/htdemucs-6s-onnx/resolve/49df9b6989cf2150840ea65b0bef77a2e471b678/htdemucs_6s_fp16weights.onnx) | HT-Demucs, six stems | 130 MB | `separation\models\htdemucs\htdemucs_6s_fp16.onnx` (this name) |

**MIDI from audio** — the transcriber and one of the models

| File | What for | Size | Put in `data\` |
| --- | --- | --- | --- |
| [`music-midi-cuda-windows-x64.zip`](https://github.com/timoncool/YuE2-Studio/releases/download/music-midi-8a5e42c4/music-midi-cuda-windows-x64.zip) | HOT-Step's `ace-midi`, unpacked | 126 MB | `midi\runtime\music-midi\` |
| [muscriptor-small](https://huggingface.co/cocktailpeanut/muscriptor-small/tree/31a8f75d6a8b5383fd71ad1371dc1620389ab722): `config.json`, `model.safetensors` | fast, 103M | 0.4 GB | `midi\models\muscriptor-small\` |
| [muscriptor-medium](https://huggingface.co/cocktailpeanut/muscriptor-medium/tree/27246ba68bd4d8f98bdec10a6edf8d7cf42a8826): `config.json`, `model.safetensors` | balanced, 307M | 1.2 GB | `midi\models\muscriptor-medium\` |
| [muscriptor-large](https://huggingface.co/cocktailpeanut/muscriptor-large/tree/87f4bf981f56f90fb5043153b3f54af3c3053da9): `config.json`, `model.safetensors` | best, 1.4B | 5.5 GB | `midi\models\muscriptor-large\` |

MuScriptor by Kyutai & Mirelo, weights CC BY-NC 4.0 (non-commercial); the mirror carries the
official files byte for byte, without the Hugging Face sign-in.

**Restore after compression**

| File | What for | Size | Put in the data folder |
| --- | --- | --- | --- |
| [`apollo-orig.gguf`](https://huggingface.co/audio-cpp/audio.cpp-gguf/resolve/73ce4162f6cce370dd533c6782b772135c1b2a8e/Apollo-GGUF/apollo-orig.gguf) | Apollo (JusperLee), weights CC BY-SA 4.0, in audio.cpp's server | 66 MB | `separation\models\apollo\` |

**The writing assistant** — one of

| File | Size | Put in the data folder |
| --- | --- | --- |
| [`gemma-4-E4B_q4_0-it.gguf`](https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf/resolve/main/gemma-4-E4B_q4_0-it.gguf) | 4.80 GB | `assistant\models\` |
| [`gemma-4-12b-it-qat-q4_0.gguf`](https://huggingface.co/google/gemma-4-12b-it-qat-q4_0-gguf/resolve/main/gemma-4-12b-it-qat-q4_0.gguf) | 6.50 GB | `assistant\models\` |

</details>

## The engine and the DLLs it needs

The generator is a native CUDA program, not a Python stack. `mm-server.exe` loads a short
chain of libraries, and the studio's job before it starts the engine is to make sure every
link in that chain is present:

```text
mm-server.exe
  ├─ ggml.dll → ggml-base.dll, ggml-cpu.dll, ggml-cuda.dll     shipped inside the app
  │                               └─ cublas64_13.dll, cublasLt64_13.dll   downloaded once
  │                               └─ nvcuda.dll                           your NVIDIA driver
  └─ vcruntime140.dll, vcruntime140_1.dll, msvcp140.dll,       Visual C++ runtime,
     msvcp140_1.dll, vcomp140.dll                               shipped inside the app
```

**Shipped inside the app.** `mm-server.exe`, the four `ggml*.dll` files and
`neural-codec.exe` are part of every release, in `resources\minimaxmusic-cpp\` beside the
main executable. They are built from the pinned `minimaxmusic.cpp` commit and never
downloaded. The Visual C++ runtime the engine and ONNX Runtime import lies there too,
app-local as Microsoft's redistribution terms allow, so nothing is installed into Windows.

**Downloaded once, on the first engine start.**

| File(s) | Where from | Size | Why |
| --- | --- | --- | --- |
| `cublas64_13.dll`, `cublasLt64_13.dll` | NVIDIA's redistributable [`libcublas-windows-x86_64-13.5.1.27-archive.zip`](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/libcublas-windows-x86_64-13.5.1.27-archive.zip) | 391 MB (zip) | The CUDA linear-algebra library `ggml-cuda.dll` is linked against. Too large, and under NVIDIA's own licence, to bundle — so it comes straight from NVIDIA. This is the **NVIDIA cuBLAS 13.5** item in the model panel. |

**Never downloaded.** `nvcuda.dll` is part of your NVIDIA driver; if the engine complains
about it, update the driver. A machine that already has the CUDA Toolkit installed has
cuBLAS on its `PATH` and downloads nothing at all.

### If the automatic download can't reach out (proxy, firewall, offline)

You can place the CUDA libraries by hand:

1. Download the cuBLAS archive from the NVIDIA link above and open the `.zip`.
2. Inside `libcublas-windows-x86_64-13.5.1.27-archive\bin\`, take `cublas64_13.dll` and
   `cublasLt64_13.dll`.
3. Drop both **next to `mm-server.exe`** — the `resources\minimaxmusic-cpp\` folder beside
   the app's main `.exe`.
4. If the engine still won't start, make sure your NVIDIA driver is current.

On startup the engine reads its own import table and fetches only what is genuinely
missing, so a hand-placed DLL is simply found and used.

## Architecture

```text
React UI ─┐
          ├─ MiniMax Music3 Studio.exe   (window + native service)
Rust axum ┘        │
                   ├─ minimaxmusic.cpp `mm-server`  (C++/CUDA, GGUF)
                   ├─ music-train.exe               (HOT-Step ace-train, LoRA training, optional)
                   └─ vst-host.exe                  (HOT-Step VST3 host, a process of its own)
```

The service is compiled into the desktop binary and supervises the C++ engine. Cloud
capabilities go through a capability catalog fetched live from OpenRouter, so the studio
never offers a model that does not declare the modality it would be used for.

Music generation, speech-to-text, the assistant and cover art are configured
independently, which makes fully local, fully cloud and hybrid setups possible without
changing anything about how projects are stored.

## Building from source

```powershell
npm --prefix app install
npm --prefix desktop install
npm --prefix desktop run build      # the studio executable
cargo test --workspace
```

Developing the UI against a running service:

```powershell
cargo run -p music-server           # service on 127.0.0.1:8765
npm --prefix app run dev            # UI on 127.0.0.1:3000
```

### Native engine

`scripts/build-minimax-runtime.ps1` builds the pinned `minimaxmusic.cpp` runtime. Releases
always stage a universal CUDA build; a card-specific build is for local testing only:

```powershell
scripts\build-minimax-runtime.ps1 -OutputDirectory .\build\engine -RuntimeBackend cuda -CudaArchitecture native
```

### Release

`scripts/build-release.ps1 -Version X.Y.Z` produces the NSIS installer, a portable
archive and a signed `latest.json` for the in-app updater. It needs the updater signing
keys: it reads them from `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`
and `TAURI_UPDATER_PUBKEY` if they are set, and otherwise from
`%USERPROFILE%\.tauri\mm3-release.key`, its `.pub`, and `.password` beside them. It stops
if it can find the key neither way. Model weights are never included in an installer.

### macOS and Linux

Linux packages are built on the release machine in an Ubuntu 22.04 container (glibc 2.35; Docker, under WSL on
Windows): `scripts/build-linux-docker.sh <output folder>` builds the committed HEAD with
`scripts/build-release-linux.sh` and checks that the engine starts. Only the .dmg is built on GitHub, by
the `macOS build` workflow (`.github/workflows/release-unix.yml`, started by hand, optionally with a
release tag to attach it to): there is no Mac on the release machine.

On macOS (Xcode command line tools and CMake), the engine is built from the pinned commit with
Metal, and again whenever `engines/minimaxmusic-cpp-source.json` moves to a new commit:

```bash
scripts/build-minimax-runtime.sh ~/mm3-engine          # builds the pinned commit with Metal
MINIMAX_MM_SERVER_ROOT=~/mm3-engine cargo run -p music-server
scripts/build-release-macos.sh                         # the .dmg, engine and Audio to MIDI inside
```

Audio to MIDI is Windows-only as a download; on macOS `scripts/build-midi-runtime.sh <dir>`
builds HOT-Step's `ace-midi` with Metal (point `MM3_MIDI_BIN` at the resulting `music-midi`;
the dmg bundles it).

On Linux (CMake, Ninja, the Vulkan headers and `glslc`), `scripts/build-minimax-runtime-linux.sh <dir>`
builds `mm-server` with Vulkan and a processor build of ggml for every CPU generation, its
libraries found beside it; `scripts/build-release-linux.sh` makes the .deb and the AppImage.

`MINIMAX_MM_SERVER_ROOT` (or `MINIMAX_MM_SERVER_BIN`, the path of `mm-server` itself) tells the
studio where the engine is. `Auto` lets the engine choose its device, Metal on a Mac and Vulkan
on Linux, and falls back to the processor. On macOS the studio keeps its data in
`~/Library/Application Support/MiniMax Music3 Studio`.

## Anonymous statistics and news

The studio asks the author's server for news at start and then every hour. The request carries no id, so news
arrive whatever you choose below: new items appear on top of the News page or as a strip across the top of the window,
and with no connection the studio shows the news of its release.

The setup screen of the first start has a checkbox **Send anonymous usage statistics**, checked by default. The same
switch is in Settings → Anonymous statistics, next to **What is sent** (the exact report of today) and **New install
id**. While it is checked, the studio sends a day's report a minute after start, every six hours, two minutes after
work ends and when it closes (a later report of the same day replaces the earlier one):

- a random install id made on this computer, not tied to the hardware or an account; unchecking the box deletes it;
- the studio and its version, the OS name and version, the window language;
- the graphics card as vendor, a video memory bucket (up to 8, 12, 16, 24+ GB) and the backend (CUDA, Vulkan or
  processor);
- how many songs were made, failed or were cancelled that day, and the model sets they were made on: a ready-made
  set by name with its parts, one put together by hand by its parts, each with its number of songs;
- why a song failed, as one line with paths, names, links and anything in quotes removed on this computer before it
  leaves; the server keeps these reasons 30 days.

Never: lyrics, prompts, audio, file names or paths, anything personal. The server keeps the country Cloudflare
reports for the connection, not the IP address. `DO_NOT_TRACK=1` or `STUDIO_TELEMETRY=0` in the environment turns
statistics off entirely: no id exists and nothing is counted.

## Other Projects by [@timoncool](https://github.com/timoncool)

| Project | Description |
|---------|-------------|
| [ACE-Step Studio](https://github.com/timoncool/ACE-Step-Studio) | Local AI music generation on ACE-Step — the studio this one grew out of |
| [ACE-Step Studio · Pinokio](https://github.com/timoncool/ACE-Step-Studio-pinokio) | One-click cross-platform launcher for ACE-Step Studio |
| [telegram-api-mcp](https://github.com/timoncool/telegram-api-mcp) | Full Telegram Bot API as an MCP server |
| [civitai-mcp-ultimate](https://github.com/timoncool/civitai-mcp-ultimate) | Civitai search, downloads and trend analysis over MCP |

## Authors

- **Nerual Dreming** — [Telegram](https://t.me/nerual_dreming) | [X](https://x.com/nerualdreming) | [neuro-cartel.com](https://neuro-cartel.com) | [ArtGeneration.me](https://artgeneration.me)
- **Нейро-Софт** — [Telegram](https://t.me/neuroport) | portable neural networks

## Support the Author

I build open-source software and do AI research. Most of what I create is free and available to everyone. Your donations help me keep creating without worrying about where the next meal comes from =)

<!-- donate:start -->
<p>
<a href="https://app.lava.top/timoncool"><img src=".github/donate/en-lava-button-7bb523e7.svg" alt="From any country, including China. One-time donation · Monthly support. Visa · Mastercard · Apple Pay · PayPal · JCB · Diners Club · Discover · PIX · SEPA · iDEAL / Wero · Bancontact · MB WAY · Mir · SBP" width="450"></a>&nbsp;&nbsp;<a href="https://boosty.to/neuro_art"><img src=".github/donate/en-boosty-button-024a53dd.svg" alt="From Russia, Belarus or CIS. Monthly subscription. Visa / Mastercard from any country (USD, EUR) · Russian cards (Mir) · SBP · SberPay" width="370"></a>
</p>
<p>
<a href="DONATE.md"><b>All the ways to support, with instructions</b></a> · <a href="https://timoncool.github.io/MiniMax-Music3-Studio/donate.html">on the site</a>
</p>
<!-- donate:end -->

## Star History

<a href="https://github.com/timoncool/MiniMax-Music3-Studio/stargazers">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/stars-dark.svg" />
   <source media="(prefers-color-scheme: light)" srcset="docs/stars-light.svg" />
   <img alt="Star history chart" src="docs/stars-light.svg" />
 </picture>
</a>

## Licensing

This studio is a fork of ACE-Step Studio with ACE inference replaced by MiniMax Music3;
the ACE sources live in their own repository. MiniMax Music3 weights are governed by their
own community license — commercial use must display the MiniMax-Music3 name and implement
the safeguards that license requires.

One bundled component is under a different licence: the visualiser's spectrum looks come from
[audioMotion-analyzer](https://github.com/hvianna/audioMotion-analyzer), which is **AGPL-3.0**;
its source, like the studio's, is public.

What changed and when is in [CHANGELOG.md](CHANGELOG.md).

## Acknowledgements

- [ryohey](https://github.com/ryohey) for [Signal](https://github.com/ryohey/signal) (MIT), built from [the studio fork](https://github.com/timoncool/signal/tree/studio), and Milton Paredes for the bundled A320U SoundFonts (GPL-2.0). License notices are kept in [licenses](licenses).

- [MiniMax](https://huggingface.co/MiniMaxAI) for MiniMax Music3.
- [Serveurperso](https://github.com/ServeurpersoCom) for minimaxmusic.cpp.
- [scragnog](https://github.com/scragnog) for the GGUF conversions in
  [scragnog/MiniMax-Music3-GGUF](https://huggingface.co/scragnog/MiniMax-Music3-GGUF) and
  for [HOT-Step-CPP](https://github.com/scragnog/HOT-Step-CPP): the LoRA trainer the studio
  runs (`mm3-codes` and `mm3-lm-train` with the HOT-PiZZA recipe), the VST3 host, and the
  noise reduction, Spectral Lifter and mastering designs the audio processing is ported from.
- [sergree](https://github.com/sergree) for [matchering](https://github.com/sergree/matchering),
  the reference mastering algorithm, and [jeankassio](https://github.com/jeankassio) for the
  vocal naturalizer in [ComfyUI_MusicTools](https://github.com/jeankassio/ComfyUI_MusicTools).
- [ntc-ai](https://huggingface.co/ntc-ai) for the sliders in the LoRA catalogue, each
  credited and linked on its card.
- The [LAME](https://lame.sourceforge.io) project for the MP3 encoder, [Xiph.Org](https://xiph.org/flac/) for libFLAC, the FLAC encoder, and [Serial-ATA](https://github.com/Serial-ATA/lofty-rs) for lofty, which writes the tags.
- [crmne](https://github.com/crmne) for [Spotifast](https://github.com/crmne/spotifast) (MIT): the equalizer solves its band gains as its `eq.rs` does.
- [Jordan Eldredge](https://github.com/captbaritone) and the Webamp team for [Webamp](https://github.com/captbaritone/webamp) (MIT), which the Winamp mode runs, and for the [Winamp Skin Museum](https://skins.webamp.org). Winamp and its base skin are Nullsoft's.
- [Jordan Berg](https://github.com/jberg) for [Butterchurn](https://github.com/jberg/butterchurn) and [butterchurn-presets](https://github.com/jberg/butterchurn-presets) (MIT), MilkDrop in the browser. MilkDrop itself is Ryan Geiss's, and each preset is its author's, named in its title.
- [Henrique Vianna](https://github.com/hvianna) for [audioMotion-analyzer](https://github.com/hvianna/audioMotion-analyzer) (AGPL-3.0), the spectrum looks of the visualiser.
- [Borewit](https://github.com/Borewit) for [music-metadata](https://github.com/Borewit/music-metadata) (MIT) and [Stuart Knightley](https://github.com/Stuk) for [JSZip](https://github.com/Stuk/jszip) (MIT), which read tracks and skins in the Winamp mode.
- The authors of the skins that come with the studio: Winamp's base skin 2.91 (Nullsoft); Winamp5 Classified (Sven Kistner, Zarko Jovic, GuidoD, Wildrose-Wally); Winamp3 Classified (Steve Gedikian, John Slegers, PeterPan, Wildrose-Wally); Bento Classified and Internet Archive (LuigiHann); Mac OS X 1.5 Aqua (DeeLight); TopazAmp (Kelly McLarnon); Vizor (ViDA); Zaxon Remake (Daniel Jansson); Green Dimension V2 (its author, who signs the readme in ASCII art); XMMS Turquoise (from the XMMS project). Each skin keeps its own readme inside the .wsz.
- [Wikimedia Commons](https://commons.wikimedia.org) and the photographers and filmmakers who give their work to it under CC0 or into the public domain, many of them through [Unsplash](https://unsplash.com): the pictures and clips a track and its video can wear. A chosen picture keeps a link to its page.
- [Florian Körner](https://github.com/FlorianKoerner) for [DiceBear](https://www.dicebear.com) (MIT) and the authors of its CC0 styles, the patterns a track without a cover wears, and the [resvg](https://github.com/linebender/resvg) authors, whose renderer writes them into the track as PNG.
- [MRafStudio](https://github.com/MRafStudio) for the ideas of [pull request #34](https://github.com/timoncool/YuE2-Studio/pull/34): the Activity log, sorting, likes kept in the library and stems under their song.
- [stalexxx](https://github.com/stalexxx) for the macOS port of [YuE2 Studio pull request #51](https://github.com/timoncool/YuE2-Studio/pull/51), the service on macOS with Metal that this studio follows, and [SkySlider](https://github.com/SkySlider) for the Linux pieces from SkySlider's fork of YuE2 Studio: adapter detection and the parent-death signal.
