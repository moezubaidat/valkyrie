# Valkyrie release notes

## Beta 1 (version 1.0)

- **Source snapshot:** commit `f84060a`
- **App version:** 1.0 (version code 1)
- **Android:** arm64 phones only; the build allows Android 7.0 and newer, but only a Samsung Galaxy S25 Ultra has been tested.
- **APK SHA-256:** to be added at release (see [INSTALL_AND_VERIFY.md](INSTALL_AND_VERIFY.md))
- **App name and id:** not final. A later version may install as a separate app.

## What is in this beta

- **Talk or type.** She listens continuously (see below) and answers out loud, or you can type.
- **On-phone voice.** Her main voice, Wild One, is made on the phone with the Qwen3-TTS engine. No internet is needed for her voice once the files are downloaded. Seven more voices are in the Voice Library.
- **Mood voices.** On by default: she can pick a different voice from the library to match the mood of a reply.
- **Bring your own AI.** One Providers screen for Gemini, Groq, OpenRouter, OpenAI, Claude, Hugging Face, NVIDIA, Ollama (https only) and any OpenAI-compatible address. Drag to set the order. If one is busy, she tries once more, then the next one.
- **Guided key setup** with a Test button for each key.
- **Speech-to-text** with Groq (Whisper) or Gemini. She understands English and Arabic and replies in English.
- **Web search** through Gemini.
- **Personality.** Teasing, bold and flirty, with a "Wildness" setting (Calm, Playful, Wild). Never sexual at any level, and calm when you are down.
- **Memory.** She remembers your name and facts you choose to keep. You can edit them.
- **One-time voice download** (about 884 MB) with progress, Wi-Fi warning, pause and resume, and a SHA-256 check of every file.
- **Privacy basics.** "Before we start" notice, keys stored encrypted, no cloud backup, no analytics, Delete my data. See [PRIVACY.md](PRIVACY.md).
- **Safety nets.** If the voice engine crashes twice in a row, she answers in text with a note instead of crashing again. If the phone gets too hot, she switches to text.
- **App icons.** Eight icons to choose from. The app closes once to apply a new icon.

## Known limits

- **Heat:** at 40 °C (battery) she switches to text-only, and her voice comes back below 37 °C. Our one test: in a 16 °C room, the battery reached 40.0 °C after 12 minutes of nonstop voice chat. A warm room will be worse.
- **Speed:** her voice is made at about real-time speed when the phone is cool, slower when warm. Short replies start in about 3–5 s; long stories in about 11–14 s.
- **Long replies:** if a reply takes more than about 15 seconds to come back from the AI service, she says she can't reach her brain right now.
- **Free tiers:** Groq speech-to-text allows about 100 requests a day on the free tier; after that Gemini transcribes. Gemini web search has its own small limit.
- **Flagship phones only:** arm64 with about 8 GB of RAM or more. Smaller phones get a one-time note.
- **Stop** cannot interrupt the voice engine in the middle of a sentence piece; that piece finishes silently in the background.
- **Not tested yet:** forcing a crash on the phone to test the crash guard (checked in code only).

### Technical note: 16 KB memory pages

The four voice-engine libraries are built for 4 KB memory pages. Google Play will require 16 KB support for new apps. This does not matter for a direct APK install, which is how this beta is shared. It will be fixed before any Play Store release.

## Microphone and always-listening

- There is **no wake word**. While the app is open and listening is on, the microphone is on all the time. Listening starts by itself when you open the app.
- A **foreground service** keeps listening with the screen off. You always see a notification: "Valkyrie is listening", with a Stop button. The app also keeps the processor awake while this runs.
- Sound is checked **on the phone** every 0.1 s. Only clips that look like speech are sent, to Groq or Gemini, for speech-to-text. Very short clips and click-like sounds are dropped on the phone. Clips are kept in memory only, not saved as files.
- The microphone pauses while she is speaking.
- To stop: tap the mic button in the app, or swipe the app away from Recent apps. The notification's Stop button ends the background service; to be sure the microphone is off, also pause it in the app or close the app.

Full details: [PRIVACY.md](PRIVACY.md).

## Voice provenance

### How the voices were made

All 8 voices were designed from **text descriptions only** (no recording of a real person), with **Qwen3-TTS 1.7B VoiceDesign** (model `Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign`, Apache-2.0) and the Python package **qwen-tts 0.1.1** (Apache-2.0, Alibaba Qwen Team), on the developer's PC. Each design produced one short WAV file (24 kHz, mono).

From each WAV, a small voice profile (`*.speaker.json`, about 16.6 KB) was then made with the **Qwen3-TTS 0.6B Base** model. Those 8 profiles are what ships inside the app.

No sign of a real person's voice was found for any of the 8. Whether Qwen's terms allow commercial use of voices made with VoiceDesign is **UNCONFIRMED** (this beta is free).

### Files and timestamps

Paths are shown relative to the voice lab folder (`<VoiceLab>`) and the app source (`app/src/main/assets/profiles/`). Times are the file system's creation (C) and last-modified (M) times, local PC time, 12 December 2026. Read-only check on 17 December 2026.

**Design scripts**

| Script | Made which voices | Created | Modified |
|---|---|---|---|
| `<VoiceLab>\generate_auditions.py` | Audition 1, 2, 4 | 02:20:07 | 02:20:07 |
| `<VoiceLab>\generate_refined.py` | Refined 1 Cute, Refined 2 Breathy | 03:11:57 | 03:11:57 |
| `<VoiceLab>\generate_v3.py` | Emotional Heroine | 03:23:24 | 03:23:24 |
| `<VoiceLab>\generate_v4.py` | Final Warm Voice | 03:28:57 | **03:34:17** |
| `<VoiceLab>\generate_v5.py` | The Wild One | 03:45:32 | 03:45:32 |

**Source WAVs (the designed voices)**

| Voice | File | Size (bytes) | Created | Modified |
|---|---|---|---|---|
| Audition 1 | `<VoiceLab>\auditions\Valkyrie_Audition_1.wav` | 414,764 | 02:20:34 | 02:20:34 |
| Audition 2 | `<VoiceLab>\auditions\Valkyrie_Audition_2.wav` | 426,284 | 02:20:49 | 02:20:49 |
| Audition 4 | `<VoiceLab>\auditions\Valkyrie_Audition_4.wav` | 453,164 | 02:21:18 | 02:21:18 |
| Refined 1 Cute | `<VoiceLab>\auditions_v2\Valkyrie_Refined_1_Cute.wav` | 645,164 | 03:12:44 | 03:12:44 |
| Refined 2 Breathy | `<VoiceLab>\auditions_v2\Valkyrie_Refined_2_Breathy.wav` | 629,804 | 03:13:05 | 03:13:05 |
| Emotional Heroine | `<VoiceLab>\auditions_v3\Valkyrie_26_Emotional_Heroine.wav` | 1,117,484 | 03:24:54 | 03:24:54 |
| Final Warm Voice | `<VoiceLab>\auditions_v4\Valkyrie_Final_Warm_Voice.wav` | 1,052,204 | 03:35:50 | 03:35:50 |
| The Wild One | `<VoiceLab>\auditions_v5\Valkyrie_V5_The_Wild_One.wav` | 1,420,844 | 03:46:29 | 03:46:29 |

**Voice profiles shipped in the app**

| Profile | File | Size (bytes) | Created | Modified |
|---|---|---|---|---|
| Audition 4 | `audition_4.speaker.json` | 16,709 | 06:56:40 | 03:50:45 |
| Audition 2 | `audition_2.speaker.json` | 16,699 | 06:56:40 | 03:50:52 |
| Audition 1 | `audition_1.speaker.json` | 16,710 | 06:56:40 | 03:51:01 |
| Refined 1 Cute | `refined_1_cute.speaker.json` | 16,582 | 06:56:41 | 03:51:09 |
| Refined 2 Breathy | `refined_2_breathy.speaker.json` | 16,662 | 06:56:41 | 03:51:19 |
| Emotional Heroine | `emotional_heroine.speaker.json` | 16,745 | 06:56:41 | 03:51:31 |
| Final Warm Voice | `final_warm_voice.speaker.json` | 16,642 | 06:56:41 | 03:51:41 |
| Wild One | `wild_one.speaker.json` | 16,687 | 06:56:41 | 03:51:52 |

### What the timestamps show, and what differs

- **Not made at the same time.** The 8 WAVs were written over about 86 minutes (02:20:34 to 03:46:29), in five separate runs, into five separate folders. Each WAV was written shortly after its script was created.
- **`generate_v4.py` (Final Warm Voice) is the only script edited after it was created:** created 03:28:57, last modified 03:34:17. Its WAV was written at 03:35:50, after that last edit.
- **Profiles:** the "created" time (06:56) is when the files were copied into the app folder; copying resets the creation time. The "modified" times (03:50:45 to 03:51:52) are a few minutes after the last WAV.
- **Backup copies:** a second copy of the WAVs and scripts exists in an archive folder. Their sizes and modified times match the originals; their created times (04:25) are the copy time.
- **Place:** all source files sit in one voice lab folder on the developer's PC. The scripts load the VoiceDesign model from a local folder and run on the PC's graphics card. The profile notes say the profiles were extracted on the phone; that step was not re-checked here.

### Final Warm Voice: not fully proven, and it IS in this beta

- **Provenance: UNCONFIRMED.** The current `generate_v4.py` loads the VoiceDesign model and calls its voice-design function with a text description, like the other scripts. But the script was edited after it was first created, and there is no run log, so it cannot be proven that this exact version produced the WAV. An earlier check also could not confirm it. Very likely a text-designed voice, like the others, but not proven.
- **Shipped: YES.** `final_warm_voice.speaker.json` is inside this build. It is listed in the Voice Library, and with mood voices on (the default) it is the voice used for caring replies.
