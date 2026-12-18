# Valkyrie

Valkyrie is an AI voice companion for Android. You talk to her, and she talks back.

- Free beta.
- Made by one person.
- Not on any app store yet. You install it directly from this page.

## Who it is for

- **Phones:** flagship Android phones only. You need a 64-bit (arm64) phone with about 8 GB of RAM or more. Her voice runs on the phone, and it is heavy work. On smaller phones the app shows a one-time note and may be slow or unstable.
- **Tested on:** one phone so far, a Samsung Galaxy S25 Ultra. Other phones are untested.
- **Age:** adults only, 18+. Valkyrie is bold, teasing and flirty. She is never sexual or explicit, at any setting.

## How it works

1. Her voice ("Wild One" and seven other voices) is made on your phone, offline.
2. Her thinking (the chat replies) comes from an AI service, using **your own API key**.
3. You can add keys from Gemini, Groq, OpenRouter, OpenAI, Claude, Hugging Face, NVIDIA, or any OpenAI-compatible address (https only).
4. When you speak, a short audio clip goes to Groq or Gemini to be turned into text.
5. You bring your own keys, so you also follow each service's own terms and limits.

A free Gemini key is enough to start: it covers chat, speech-to-text and web search.

## Install

1. Open the **Releases** section of this page and download the APK file.
2. Check the file (optional, but recommended). See [INSTALL_AND_VERIFY.md](INSTALL_AND_VERIFY.md).
3. Open the APK on your phone. Android will ask you to **allow installs from this source** (your browser or file app). Allow it for this install only, if you like.
4. **Google Play Protect may warn you**, because the app does not come from a store. This is expected for a direct install. Read the warning and decide for yourself.
5. Open Valkyrie. Read the "Before we start" screen. Nothing starts before you tap "I agree".
6. Add at least one API key and tap Test.
7. Use **Wi-Fi** for the first start: she downloads her voice files once (about **884 MB**). Each file is checked with SHA-256 after download. Until the download is done, she replies in text.

## Honest limits

- **Heat.** Making her voice on the phone is hard work, and the phone gets warm. When the battery reaches **40 °C**, she switches to text-only replies. Her voice comes back when the phone cools below 37 °C. In our one test, in a 16 °C room, the battery reached 40 °C after 12 minutes of nonstop voice chat. A warmer room will be worse.
- **Speed.** Short replies start speaking in about 3–5 seconds. Long stories can take 11–14 seconds to start.
- **Free API limits.** Free tiers have daily limits. For example, Groq's free speech-to-text allows about 100 requests a day. When a service is busy or out of quota, she tries once more, then tries your next provider. If all fail, she says she can't reach her brain right now.
- **She is not a person.** Valkyrie is software. She does not feel, and she does not know you the way a person does.
- **She can be wrong.** Her answers come from AI services, and AI makes mistakes. Do not rely on her for medical, legal, money or safety decisions.
- **Beta.** Things may break. The app name and app id may still change, so a later version may install as a separate app.

## Privacy

Short version: your chats, memory, settings and keys stay on your phone. Your messages go to the AI service whose key you added. The microphone listens continuously while the app is running, with a visible notification.

Full details: [PRIVACY.md](PRIVACY.md).

## Feedback

Please use **GitHub Issues** on this page for bugs, questions and ideas.

Do not paste API keys, personal details or private chat text into an issue. Issues are public.

<!--
## Support
(placeholder: no donation link yet)
-->

## Other documents

- [PRIVACY.md](PRIVACY.md): what stays on the phone and what leaves it
- [RELEASE_NOTES.md](RELEASE_NOTES.md): what is in this beta
- [INSTALL_AND_VERIFY.md](INSTALL_AND_VERIFY.md): install, check the download, remove the app
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): open-source parts and their licences

## Not affiliated

Valkyrie is not affiliated with, endorsed by or sponsored by Alibaba/Qwen, Google, Groq, OpenAI, Anthropic or any other provider. Their names are used only to say which services the app can connect to.

## Licence

Valkyrie is closed source, all rights reserved. Free to use during the beta.

Legal and licences: see LEGAL_AND_LICENSES.md.

How it was built! read  (HOW_VALKYRIE_WAS_BUILT.md)
