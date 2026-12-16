# Third-party notices

Valkyrie itself is closed source, all rights reserved. It is built with, and downloads, the open-source parts below. Thank you to everyone who made them.

**Status key**
- **CONFIRMED**: the licence was seen in a licence file, package record or official document.
- **UNCONFIRMED**: not yet checked against a primary source, or a detail is still unknown. Treat these as open.

Checked on 17 December 2026, against the app's build files for source snapshot `f84060a` and the project's licence notes.

## 1. Inside the app (shipped in the APK)

| Component | What it does | Licence | Source | Status |
|---|---|---|---|---|
| Kotlin standard library (Kotlin 2.5.0) | Programming language runtime | Apache-2.0 | JetBrains, https://github.com/JetBrains/kotlin | CONFIRMED (app's Licenses screen) |
| AndroidX Core KTX 1.19.1 | Android helpers | Apache-2.0 | Google, https://developer.android.com/jetpack/androidx | CONFIRMED (app's Licenses screen) |
| AndroidX Lifecycle Runtime KTX 2.11.1 | App lifecycle | Apache-2.0 | Google, AndroidX | CONFIRMED (app's Licenses screen) |
| AndroidX Activity Compose 1.13.0 | Screen host | Apache-2.0 | Google, AndroidX | CONFIRMED (app's Licenses screen) |
| Jetpack Compose (BOM 2026.12.00): UI, UI Graphics, UI Tooling Preview, Foundation, Material 3 | User interface | Apache-2.0 | Google, AndroidX | CONFIRMED (app's Licenses screen) |
| Libraries these pull in automatically (transitive dependencies) | Various | Expected Apache-2.0 (AndroidX and Kotlin) | Gradle dependency tree | UNCONFIRMED: no full dependency report was run for this page |
| ggml (`libggml-base.so`, `libggml-cpu.so`, `libggml.so`) | Math engine for the on-phone voice | MIT, "Copyright (c) 2023-2026 The ggml authors" | https://github.com/ggml-org/ggml (copy bundled in qwen3-tts.cpp) | CONFIRMED (LICENSE file in the source copy used for the build) |
| qwen3-tts.cpp and its JNI bridge (`libqwen3_tts_jni.so`) | Runs Qwen3-TTS on the phone; the bridge connects it to the app | MIT, "Copyright (c) 2026 Danmoreng" (upstream) | https://github.com/Danmoreng/qwen3-tts.cpp | **UNCONFIRMED**: the upstream LICENSE file is MIT and the bridge file is byte-identical to upstream, but whether the rest of the local copy has changes is unknown (no history in it) |
| predict-woo/qwen3-tts.cpp | Original project that qwen3-tts.cpp was forked from | Unknown | predict-woo/qwen3-tts.cpp (named in the upstream README) | **UNCONFIRMED**: licence and copyright line not checked |
| 8 voice profiles (`*.speaker.json`) | The 8 voices | Made by the Valkyrie developer with the Apache-2.0 tools in section 3 | See [RELEASE_NOTES.md](RELEASE_NOTES.md), "Voice provenance" | Made from text descriptions: CONFIRMED for 7. Final Warm Voice: **UNCONFIRMED**. Commercial use of VoiceDesign output under Qwen's terms: **UNCONFIRMED** |

## 2. Downloaded by the app on first start (about 884 MB, from Hugging Face)

| Component | File | Licence | Source | Status |
|---|---|---|---|---|
| Qwen3-TTS 0.6B Base (voice model) | `qwen-talker-0.6b-base-Q4_K_M.gguf` | Apache-2.0 | Qwen team (Alibaba Cloud) | CONFIRMED: Qwen3-TTS technical report, checked by the developer |
| Qwen3-TTS-Tokenizer-12Hz (audio codec) | `qwen-tokenizer-12hz-Q4_K_M.gguf` | Apache-2.0 | Qwen team (Alibaba Cloud) | **UNCONFIRMED**: Apache-2.0 is expected, but no licence file or model card for the tokenizer was checked for this page |
| GGUF conversions of the two models above | Both files above | Repo lists Apache-2.0 for the upstream models and MIT for the GGUF tooling | https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF | Repo statement as read by the developer. **UNCONFIRMED**: which tool made these files (qwentts.cpp or qwen3-tts.cpp) |

## 3. Tools used to make the voices (on the developer's PC, not shipped)

| Tool | Licence | Source | Status |
|---|---|---|---|
| Qwen3-TTS 1.7B VoiceDesign (`Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign`) | Apache-2.0 | Qwen team, Hugging Face | CONFIRMED (model README on disk: `license: apache-2.0`) |
| qwen-tts 0.1.1 (Python package) | Apache-2.0 | Alibaba Qwen Team, https://github.com/Qwen/Qwen3-TTS | CONFIRMED (package record on disk: `License: Apache-2.0`) |

## 4. Used only to build or test (not shipped in the APK)

| Component | Licence | Status |
|---|---|---|
| Android Gradle Plugin 9.5.3, Kotlin Compose compiler plugin 2.5.0 | Apache-2.0 | Build tools only |
| AndroidX Test JUnit 1.3.0, Espresso Core 3.7.0, Compose UI Test (JUnit4, Manifest), Compose UI Tooling | Apache-2.0 | Tests and debug builds only |
| JUnit 4.13.2 | Eclipse Public License 1.0 | Tests only |

## 5. Online services (not part of the app)

Gemini (Google), Groq, OpenRouter, OpenAI, Claude (Anthropic), Hugging Face, NVIDIA, Ollama and custom addresses are online services. You connect to them with your own keys, under their own terms. Hugging Face also hosts the voice-file download. Valkyrie is not affiliated with any of them.

---

## Licence texts

### Apache License 2.0

Used by: Kotlin standard library, AndroidX, Jetpack Compose, Qwen3-TTS models (0.6B Base, and the tokenizer if confirmed), Qwen3-TTS 1.7B VoiceDesign, qwen-tts.

The full text is at https://www.apache.org/licenses/LICENSE-2.0 and must be shipped with any copy of these parts, together with any NOTICE files their authors provide. (To do: ship the full text inside the app; today the app's Licenses screen links to it.)

Standard notice:

```
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

Notice for the Qwen3-TTS models used by Valkyrie:

```
Qwen3-TTS models by the Qwen team, Alibaba Cloud.
Licensed under the Apache License, Version 2.0.
The model files downloaded by Valkyrie are GGUF conversions
(quantized, Q4_K_M) from the Hugging Face repository
Serveurperso/Qwen3-TTS-GGUF. They are modified from the original
format by that conversion.
```

### MIT License: ggml

```
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### MIT License: qwen3-tts.cpp (upstream)

```
MIT License

Copyright (c) 2026 Danmoreng

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Both MIT texts above were compared line by line with the LICENSE files in the source copy used to build the engine, and match.

### Eclipse Public License 1.0: JUnit

Used for tests only; not shipped. Text: https://www.eclipse.org/legal/epl-v10.html
