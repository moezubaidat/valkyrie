# Valkyrie release notes

## 0.1.3-beta (current)

- **File:** `Valkyrie-0.1.3-beta-release-signed.apk` (26,179,226 bytes)
- **APK SHA-256:** `E448A91600DC8167E36C31C3148E815F2116148CEDCAC436FB91096FC2270C0B`
- **Signing certificate:** `CN=Valkyrie`, RSA 4096-bit. Certificate SHA-256: `B3:7F:BF:6A:C0:9E:EA:BC:E4:89:0A:92:74:0D:0D:76:21:5B:B7:C1:F1:D7:6E:FB:7D:BB:16:57:0F:30:76:9D` (the same certificate as before)
- **Source snapshot:** commit `6cf29f4`
- **App version:** 0.1.3-beta (version code 5)
- **App id:** `io.github.moezubaidat.valkyrie` (final). Later versions install over this one.
- **Android:** arm64 phones only; the build allows Android 7.0 and newer, but only a Samsung Galaxy S25 Ultra has been tested.
- How to check the file and the signer: [INSTALL_AND_VERIFY.md](INSTALL_AND_VERIFY.md).

**First public release.** 0.1.0-beta was signed but never published, because of the voice preview bug fixed below. If you never installed a test build, this is a new install: the "Before we start" screen, your API keys, and the one-time voice download (about 884 MB).

## Good to know

- **English only for now.** Her voice speaks English only for now.
- **Her voice may pause when the phone is hot.** She then answers in text until the phone cools down.
- **She is an AI companion, not a therapist or a doctor, and not for emergencies.** In an emergency, call your local emergency number.
- **You bring your own API key.** Her chat replies come from an AI service you choose, with your own key, under that service's terms.
- **Free provider limits apply.** Each AI service sets its own free limits, and they can change. The free Groq hearing (speech-to-text) limit is **daily**. If you also add a Gemini key, hearing switches to Gemini automatically when Groq's limit is reached. Without one, the app shows "Hearing paused" and the time of the next try, and you can still type.
- **The logo artwork was made with AI image tools.**
- **Donations are optional.** If a donation option is added later, a donation is a gift. It is not payment for a service, and it does not buy any feature, support or promise.

## What changed since 0.1.0-beta

- **Voice Library previews play.** Short preview clips (under about 2.7 seconds) were silent on some phones, and a preview could wait 15 seconds in silence. Every preview now plays. If playback ever stalls, you see "Preview couldn't play. Tap Preview to try again." after 2 seconds.
- **The microphone comes back after a preview.** Whether a preview ends, fails, or is stopped (a second preview, picking a voice, Stop, or closing Settings), listening returns to how it was. The screen shows "speaking" while a preview plays.
- **Hearing limit handled.** When Groq's free hearing limit is reached, hearing switches to Gemini if you added a Gemini key ("Switched hearing to Gemini"). Otherwise the screen shows **HEARING PAUSED** with the time of the next try, instead of saying "listening".
- **A failing voice switches back.** If the voice you picked fails, or the voice engine is turned off by its crash guard, she switches back to the last voice that worked and tells you in one line ("This voice failed, switched back to …").
- **Voice renamed:** Spark is now called **Pixie**. Voice Library: Velvet, Grace, Honey, Pixie, Ember, Solace and Dusk; main voice Rogue.
- **"Before we start" version 5** (new voice name). Everyone sees it again and agrees again.
- **Screen polish:** white status bar and navigation bar icons on the dark background on every screen; the word under the orb no longer overlaps the chat handle.

## 0.1.0-beta (signed, never published)

- File `Valkyrie-0.1.0-beta-release-signed.apk`, SHA-256 `93E58CC1186202C677D946291C929D091BBF93A730D2FB367C5B0EDC72849953`, version code 2, commit `2d7ac3b`. Held back because Voice Library previews could be silent. Replaced by 0.1.3-beta.

## What changed in 0.1.0-beta, since beta 1

- **New look:** a new app icon (adaptive, with a themed-icon version for Android 13+), the Valkyrie logo on the "Before we start" screen, in About and on the start-up screen.
- **The icon picker is gone.** The eight switchable app icons were removed; there is one icon now.
- **"Before we start" version 4** (now 5). A new "What Valkyrie is" part (not a therapist or doctor, not for emergencies; English only; voice may pause when hot) and the new voice names. Everyone sees it again and agrees again.
- **Voice names:** her main voice is now called **Rogue** (it was "Wild One"). The Voice Library voices are Velvet, Grace, Honey, Pixie (called Spark in 0.1.0-beta), Ember, Solace and Dusk.
- **Floating orb (optional, off by default):** a small orb over other apps while she is on. Settings > Audio > Floating orb. It needs "Display over other apps". It only draws itself; it never reads other apps or the screen. Tap it to open Valkyrie.
- **Notification:** shows her state in one line (listening, thinking, speaking). No message text is ever shown in it.

## What is in this beta

- **Talk or type.** She listens continuously (see below) and answers out loud, or you can type.
- **On-phone voice.** Her main voice, Rogue, is made on the phone with the Qwen3-TTS engine. No internet is needed for her voice once the files are downloaded. Seven more voices are in the Voice Library. English only for now.
- **Bring your own AI.** One Providers screen for Gemini, Groq, OpenRouter, OpenAI, Claude, Hugging Face, NVIDIA, Ollama (https only) and any OpenAI-compatible address. Drag to set the order. If one is busy, she tries once more, then the next one.
- **Guided key setup** with a Test button for each key.
- **Speech-to-text** with Groq (Whisper) or Gemini. She understands English and Arabic and replies in English.
- **Web search** through Groq (browser search) or Tavily, with your own free key. Google search works only with a paid Google key. With no search set up, she says she can't search instead of guessing.
- **Personality.** Teasing, bold and flirty, with a "Wildness" setting (Calm, Playful, Wild). Designed to stay non-sexual and non-explicit, but AI can make mistakes. Calm when you are down.
- **Memory.** She remembers your name and facts you choose to keep. You can edit them.
- **One-time voice download** (about 884 MB) with progress, Wi-Fi warning, pause and resume, and a SHA-256 check of every file.
- **Privacy basics.** "Before we start" notice, keys stored encrypted, no cloud backup, no analytics, Delete my data. See [PRIVACY.md](PRIVACY.md).
- **Safety nets.** If the voice engine crashes twice in a row, she answers in text with a note instead of crashing again. If the phone gets too hot, she switches to text.
- **Floating orb** (optional, off by default). See "What changed since beta 1".

## Known limits

- **Heat:** at 40 °C (battery) she switches to text-only, and her voice comes back below 37 °C. Our one test: in a 16 °C room, the battery reached 40.0 °C after 12 minutes of nonstop voice chat. A warm room will be worse.
- **Speed:** her voice is made at about real-time speed when the phone is cool, slower when warm. Short replies start in about 3–5 s; long stories in about 11–14 s.
- **Long replies:** if a reply takes more than about 15 seconds to come back from the AI service, she says she can't reach her brain right now.
- **Free tiers:** each provider sets its own free limits, and they can change. Groq's free speech-to-text limit is daily. If it is reached and you added a Gemini key, Gemini transcribes; without one, hearing pauses until the next try (shown on screen) and you can still type. Web search through Google needs a paid Google key.
- **Flagship phones only:** arm64 with about 8 GB of RAM or more. Smaller phones get a one-time note.
- **Stop** cannot interrupt the voice engine in the middle of a sentence piece; that piece finishes silently in the background.
- **Not tested yet:** forcing a crash on the phone to test the crash guard (checked in code only).

### Technical note: 16 KB memory pages

The four voice-engine libraries are built for 4 KB memory pages. Google Play will require 16 KB support for new apps. This does not matter for a direct APK install, which is how this beta is shared. It will be fixed before any Play Store release.

## Microphone and always-listening

- There is **no wake word**. While the app is open and listening is on, the microphone is on all the time. Listening starts by itself when you open the app.
- A **foreground service** keeps listening with the screen off. You always see a notification with her state (for example "Valkyrie is listening") and a Stop button. Android requires this notification for a background microphone. The app also keeps the processor awake while this runs.
- The optional **floating orb** only shows her state and opens the app when tapped. It does not start the microphone by itself.
- Sound is checked **on the phone** every 0.1 s. Only clips that look like speech are sent, to Groq or Gemini, for speech-to-text. Very short clips and click-like sounds are dropped on the phone. Clips are kept in memory only, not saved as files.
- The microphone pauses while she is speaking.
- To stop: tap the mic button in the app, or swipe the app away from Recent apps. The notification's Stop button pauses listening (microphone off, background service ended) until you tap the mic button again.

Full details: [PRIVACY.md](PRIVACY.md).

## Voice provenance (short version)

- All 8 voices were designed from **text descriptions only** (no recording of a real person) with **Qwen3-TTS 1.7B VoiceDesign** (Apache-2.0) and the **qwen-tts 0.1.1** Python package (Apache-2.0, Alibaba Qwen Team), on the developer's PC.
- From each designed voice, a small voice profile was made with **Qwen3-TTS 0.6B Base** (Apache-2.0). Those 8 profiles are what ships in the app.
- Qwen3-TTS is released under Apache-2.0, which allows commercial use of the model. This is not legal advice.
- **One voice, Dusk, has an incomplete build record:** its design script was edited after it was first created and no run log was kept. It was very likely made the same way as the others, but that is not proven yet, and it is being re-verified.
- Detailed build records are kept privately. If you believe any voice or file here infringes your rights, please open an Issue on this page: see [LEGAL_AND_LICENSES.md](LEGAL_AND_LICENSES.md).

## Earlier: Beta 1 (version 1.0)

- Source snapshot: commit `f84060a`, version code 1, app id `com.valkyrie.com.v2`.
- Test build only. It was never published here with a SHA-256, and it is replaced by 0.1.3-beta.
