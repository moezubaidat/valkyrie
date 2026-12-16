# Valkyrie privacy notice

Last updated: 17 December 2026. Applies to the beta build described in [RELEASE_NOTES.md](RELEASE_NOTES.md).

This page explains, in plain words, what Valkyrie keeps on your phone and what leaves it. It is based on the app's actual code.

## The short version

- Your chats, her memory of you, your settings and your API keys stay on your phone.
- Your messages go to the AI service whose key you added. That is how she answers.
- When you speak, a short audio clip goes to Groq or Gemini to be turned into text.
- Her voice (Wild One and the other on-phone voices) is made on your phone. That audio never leaves it.
- There is no account, no analytics, no ads and no cloud backup.
- The developer does not receive your chats, your voice or your keys.

## What stays on your phone

- Chat history.
- Her memory of you (your name and the facts she saved).
- Settings and appearance (wallpaper, icon, voice choice).
- Your API keys, stored **encrypted**. The encryption key is held in Android's secure, hardware-backed key storage and cannot be copied out of the phone.
- The voice files (about 884 MB) and the 8 voice profiles.
- A small crash record, if the app crashes: only the time and the type of error. No chat text.

Nothing is backed up to the cloud, and nothing moves to a new phone with Android's phone-to-phone transfer. Backup is switched off in the app.

## What leaves your phone, and where it goes

| What | Goes to | When |
|---|---|---|
| Your typed or spoken message, recent chat history, her personality text, and your saved name and facts | The AI service whose key you added (for example Gemini, Groq or OpenRouter) | Every time she replies |
| A short audio clip of what you said | Groq (if you added a Groq key; Gemini is used if Groq fails) or Google Gemini (if you have no Groq key) | Each time you speak |
| Your search question and recent chat | Google Gemini (web search) | Only when she looks something up |
| Her reply text | Groq | Only if you choose Groq's optional cloud voice |
| A download request | Hugging Face | Once, to download her voice files |
| Each API key | Only its own service (your Gemini key only to Google, your Groq key only to Groq, and so on) | With each request to that service |

**Never sent anywhere by the app:** the audio of her on-phone voices (Wild One and the others), your keys (except to their own service), crash details.

**Never sent to the developer:** anything. The app has no server of its own.

### If one service is busy

If the AI service you use first is busy or out of quota, your message may go to **another service you added**, in the order you set. You can turn "Auto fallback" off in Settings > AI > Providers.

### Free tiers

Free tiers often have weaker privacy terms than paid ones:

- Google may use content sent to free-tier Gemini to improve its products.
- Some free OpenRouter models may log your prompts.

Each service has its own terms and privacy policy. Please read them. Don't share anything you want kept private.

### The phone voice (optional)

If you turn on the phone voice as a backup, the text is spoken by your phone's own text-to-speech engine. What that engine does with text is up to its maker.

## The microphone (always listening)

Please read this part carefully.

- **When the app is open and listening is on, the microphone is on all the time.** There is no wake word. Listening starts by itself each time you open the app (after you have agreed and given microphone permission).
- **It keeps running with the screen off.** The app runs a foreground service with a visible notification: "Valkyrie is listening". It also keeps the phone's processor awake so it can keep listening.
- **What happens to the sound:**
  1. The phone checks the sound every tenth of a second, on the phone, for something that looks like speech (loud enough and steady enough).
  2. Sound that does not look like speech is not sent anywhere.
  3. When it hears speech, it records a short clip: about half a second before you started, until you pause for about 0.6 seconds, or 10 seconds at most.
  4. Clips that are too short (under half a second of speech) or that look like clicks or taps are thrown away on the phone.
  5. Other clips are sent to Groq or Gemini to be turned into text (see the table above). The clip is kept in memory for this; the app does not save your voice clips as files.
- **While she is speaking**, the microphone is paused, so she doesn't hear herself.
- **Anything near the phone can be picked up**: your voice, other people's voices, a TV. If it sounds like speech, it may be sent for transcription. Pause listening when other people are talking nearby, or when you don't want to be heard.

### How to stop listening

- Tap the **mic button** in the app to pause listening.
- Or close the app from **Recent apps** (swipe it away). This stops the background service.
- The **Stop** button in the notification ends the background service. To be sure the microphone is off, also pause it in the app or close the app.

## Delete my data

**Settings > About > Data and privacy > Delete my data**

This removes from your phone:
- chat history,
- her memory of you,
- your API keys and the encryption key that protected them,
- settings, wallpaper and icon choice,
- crash and cache files.

Then the app closes. Next time you open it, you start fresh.

**What it keeps:** your voice files (about 884 MB) stay on the phone, so you don't have to download them again. To remove them too, tick **"Also remove voice files"** in the confirm box. The 8 small voice profiles built into the app are part of the app itself and stay until you uninstall it.

**Uninstalling the app** removes everything the app stored.

**Data already sent** to an AI service (your messages, audio clips, searches) is held by that service under its own terms. Delete my data cannot reach it. To stop a service from being used, remove its key in the app, or delete the key in that service's dashboard.

## Children

Valkyrie is for adults (18+) only.

## Changes

If this notice changes, the new version will be posted here with a new date. If what leaves the phone changes, the app will show its "Before we start" screen again.

## Contact

Please open an issue under **GitHub Issues** on this page. Issues are public: don't post keys, personal details or private chat text there.
