# How I built a free on-device AI voice companion with AI as my engineering team

*By Moe Zubaidat. Written December 2026, at version 0.1.3-beta.*

I'm not a software engineer. I'm a content creator. This is the story of how I built **Valkyrie**, a free Android voice companion that speaks in a voice that runs on my own phone, using AI tools for all of the engineering. It covers what worked, what didn't, and what I still don't know.

## What Valkyrie is

- A free Android app, tested on a Samsung Galaxy S25 Ultra.
- The **voice runs on the phone**. No audio is sent to a server for speaking.
- The **thinking** comes from a cloud AI of your choice, using **your own API key** (Gemini, Groq, OpenRouter, OpenAI, Claude and others). I run no server and I see no messages.
- It has 8 selectable voices, a "silk orb" interface with five states, and an optional floating orb.
- English voice only for now. Arabic text works, and an Arabic voice is parked until it can be done properly.

Download and checksums are on the repo page. It is a **beta**.

## How the work was split

- **Claude Code** did the building on my PC: code, builds, tests on the phone.
- **Claude (chat)** acted as strategist and reviewer: it decided the order of work, read the reports, and wrote the prompts I pasted into Claude Code.
- **Me**: decisions, taste, listening tests, and the things only the owner can do (signing the release, publishing, posting).

Rules that kept this safe and cheap:

- Plan mode first, manual approval on every action, "Allow once" only.
- One combined prompt per run, because usage limits are real.
- Always work on a copy, never on the original project.
- After each finished step: commit, then start fresh.
- If the same fix fails twice, stop and report instead of guessing.
- Passwords and signing keys never go into a chat. I sign releases myself in my own terminal.

## The voice: what I measured

The voice model is Qwen3-TTS (0.6B, 4-bit), running through a C++ engine on the phone's CPU.

| Test | Result |
|---|---|
| Old engine, 60-second text | took about 1.78x its length to generate |
| Optimized engine, 6 threads | about 1.20x its length |
| Speed gain | roughly 1.33x on medium text, 1.49x on long text |
| Phone heat | battery stayed under 34 C in the lab run |
| 12 min of nonstop voice chat (16 C room) | battery reached 40 C |

That last line is the real limit. **Heat, not speed.** So the app has a heat guard: at 40 C battery it switches to text-only, and brings the voice back below 37 C.

In the app, short replies start in about 3-5 seconds and long ones in 11-14 seconds. She waits until enough audio is ready so she doesn't stop mid-sentence. That is a deliberate trade-off.

The eight voices were designed from text descriptions with Qwen3-TTS 1.7B VoiceDesign, then saved as small profile files. The voice files download on first start (about 884 MB).

## What did not work

- **GPU (Vulkan):** it loaded, but the test process vanished before producing any speech. There is no speed result, so I make no claim.
- **NPU:** nothing ran on it. Research only.
- **My own speed claim:** I first believed the voice ran at 1.7-2.5x real time. That was the old engine. After reading the real numbers I corrected it. Checking beats assuming.
- A plan to add n8n automations and fine-tuning was reviewed and parked. It solved a problem I had not measured.

I also asked whether any AI model, at any price, could build a custom engine for my exact chip. The honest answer: no. AI writes code well, but chip vendors' tools, real-device testing and unknowns in the model still need time and a human in the loop.

## Choices I made on purpose

- No premium tier. Free beta, optional donations only, and donation links never appear inside the app.
- No Play Store. The APK is a direct download from GitHub Releases, signed, with a published SHA-256 so anyone can check it.
- Bring your own key, so there is no backend to run or leak.
- Message text is never kept in logs.

## Legal homework, in plain words

I'm not a lawyer, and this is not legal advice. What I found by research:

- Qwen3-TTS models are Apache-2.0, which allows commercial use.
- In the US, wholly AI-generated work isn't copyrightable, but human contributions are. So I'm documenting how everything was made.
- Several places now regulate companion chatbots: clear AI disclosure, a crisis protocol, and never presenting the app as a therapist.
- Some things are still open, and I list them publicly instead of hiding them: one voice's full build record, a trademark check, and a licence review of every dependency.

Everything known and unknown is in `LEGAL_AND_LICENSES.md`.

## What I learned

1. **Measure before you build.** Two of the biggest ideas, GPU and a custom engine, died on the evidence. That saved weeks.
2. **A written plan per run** is the cheapest safety net. Review it before approving.
3. **Keep the original untouched.** Every experiment ran on a copy.
4. **Be honest in public.** Listing the unknowns is less risky than hiding them.
5. **Small tests with a clear stop rule** beat big ambitious ones.

## Where it stands

`v0.1.3-beta` is public as a pre-release. Next is a closed test with about 20 people on flagship phones, then fixes from their reports. Speed tuning waits until real users say it matters.

If you try it, please open an Issue and tell me what broke, what felt slow, and what got hot.

Repo: https://github.com/moezubaidat/valkyrie
