# Personal Jarvis — Rohit's build (from judejulius/jarvis)

Source: https://github.com/judejulius/jarvis — MIT licence, fork allowed.
Local copy: `~/workspace/jarvis-personal/` (clone of the original, 2026-12-01).
Status: code customised locally. **NOT yet pushed to GitHub** — fork failed with
`403 Resource not accessible by integration` because the Muse GitHub App is not
installed on rohit8800one-jpg yet. Install it first:
https://github.com/apps/meta-muse-ai/installations/new — choose All repositories.
Then fork judejulius/jarvis, push this copy, and GitHub Actions (`.github/workflows/ci.yml`,
already in the repo) will build a debug APK automatically on push to main/master.

## What changed vs the original

### 1. Hindi voice — Gemini TTS is now the default (NEW)
- New cloud-voice preset in `Settings.kt` (`CLOUD_VOICES`):
  `gemini` / "Google Gemini" / model `gemini-2.5-flash-preview-tts` /
  voice `Kore` / base `https://generativelanguage.googleapis.com/v1beta`
- New `speakGemini()` in `voice/CloudVoice.kt`: POST
  `/models/{model}:generateContent?key={apiKey}` with
  `responseModalities=["AUDIO"]` + `speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName`.
  Reply JSON `candidates[0].content.parts[].inlineData.data` is base64 24 kHz PCM,
  decoded and played with `AudioOut.Playback.writePcm16(..., 24000)`.
  Gemini returns JSON, not a raw PCM stream, so it could not reuse the generic path.
- The Gemini LLM key is reused for the voice (`Settings.geminiKeyFromModels()`),
  same pattern as the existing OpenAI key reuse — paste the key once, in the
  Gemini model profile. Clear error if the key is blank.
- Other Gemini voices the user can pick in Settings: Puck (Upbeat), Zephyr (Bright),
  Charon (Informative), Fenrir, Leda, Aoede, etc. Same 30 voices speak hi-IN
  when the text is Hindi (Devanagari / Hinglish).
- Fallback order if Gemini voice fails: Kokoro (offline English) → phone system voice.

### 2. Hindi-first defaults
- `Settings.voiceEngine` default: `kokoro` → `gemini`
- `Settings.speechLanguage` default: `en` → `hi` (Google recognizer in Hindi,
  also understands Hinglish — per the original README)

### 3. Safety — mostly already safe in the original, kept + documented
- Screenshots: default OFF already (`screenshots=false`). Left unchanged.
- Cloud memory sharing: default OFF already (`share_memory_cloud=false`). Left unchanged.
- Task history: stored locally on the phone only.
- `AiMode` default left at AUTO (not forced OFFLINE): AUTO routes Hindi/Hinglish
  and hard questions to the cloud (Gemini) and simple chat to the on-phone model.
  Forcing OFFLINE would block the Gemini brain the user wants.
- No backend, no analytics added. API keys stay in the app's private storage.
- Accessibility permission is still required (screen read / tap / type) and the
  phone must still be unlocked for Jarvis to act — Android rules, code cannot change that.

## What did NOT change
- Wake word "Hey Jarvis" (offline, sherpa-onnx), offline Zipformer speech recognition,
  Kokoro offline voice, phone control via Accessibility, Share → Jarvis,
  routines, Dynamic Island, Gemini/Claude/OpenAI/Groq/Ollama LLM providers.
- App label stays "Jarvis" (AndroidManifest `android:label="Jarvis"`).
  Rename = one line in `app/src/main/AndroidManifest.xml` if wanted later.

## Build (once the fork exists)
No Android SDK is installed on this VM (no Java / Android SDK), so no local build
was run here. The repo's own CI builds the APK:
1. Push this copy to the fork's `main` branch.
2. GitHub Actions → CI → `jarvis-debug-apk` artifact → download the APK.
3. Or locally: Android Studio (JDK 17+, SDK API 35) → `./gradlew assembleDebug` →
   `adb install -r app/build/outputs/apk/debug/app-universal-debug.apk`
Then on the phone: allow install unknown apps, run the setup walkthrough
(mic, accessibility phone control, battery Unrestricted, 175 MB model downloads
on Wi-Fi, Gemini model + Test connection).

## Files changed
- `app/src/main/java/com/jarvis/assistant/Settings.kt`
- `app/src/main/java/com/jarvis/assistant/voice/CloudVoice.kt`
- `app/src/main/res/values/strings.xml` (gemini_key_hint, gemini_voice_hint)
- This file (`PERSONAL-CHANGES.md`)
