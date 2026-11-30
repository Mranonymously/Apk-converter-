# PHANTOM AI (com.phantom.ai)

A native Kotlin / Jetpack Compose personal AI assistant: voice, tool-calling agent, camera, screen
understanding, app launcher, coding studio, APK builder/installer, admin dashboard, encrypted settings and memory.

## HONEST STATUS - READ FIRST

* **This project has NOT been compiled.** It was written in an environment with no Gradle, no Android SDK and
  no network. Static checks only (balanced braces). Expect a small number of compile errors on first build
  (imports, API nuances). Fix them in Android Studio; the architecture is intact.
* **There is no debug APK in this delivery.** None was built, so none is claimed.
* Nothing here was run on a device. Treat every feature below as "implemented, untested".

## Build it

1. Install **Android Studio (Ladybug or newer)**, JDK 17+, Android SDK 35.
2. File > Open > this folder. Let it sync (it generates the Gradle wrapper; the wrapper jar is not included).
   Or from a terminal with Gradle 8.9 installed: `gradle wrapper && ./gradlew assembleDebug`.
3. APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Configure the AI (Admin > AI)

No keys are hard-coded. Enter them in the app; they are stored in `EncryptedSharedPreferences` (Android Keystore).

| Provider | Endpoint | Notes |
|---|---|---|
| OpenAI-compatible | `https://api.openai.com/v1` | needs API key; model name is editable |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | uses Google's OpenAI-compatible endpoint |
| Anthropic | `https://api.anthropic.com/v1` | provider = `anthropic` |
| Local (Ollama / LM Studio / llama.cpp) | `http://<PC-LAN-IP>:11434/v1` | no key needed for `http://` endpoints; runs on a PC/server, **not** on the phone |

Model names change; the presets are only starting points. Tool calling requires a model that supports it.
There is **no on-device model**. Without a provider, only offline commands work (open app/settings, list apps,
open camera, coding mode, custom commands).

## What is implemented (by module)

| Area | Status |
|---|---|
| Splash, animated AI core, waveform, HUD, glass UI, tablet width cap | Implemented |
| Voice: STT (Android SpeechRecognizer), TTS, voice/speed/pitch, interrupt, continuous mode, push-to-talk | Implemented |
| Languages | English/Urdu/Hindi/Arabic locales selectable. Roman Urdu = recognised as English/Urdu text; the LLM handles it. Quality depends on the device's speech engine. Urdu TTS needs an Urdu voice installed. |
| Wake phrase | Only inside Background mode (foreground service loop that filters utterances by the phrase). This is battery-heavy, not true low-power hotword detection, and OEMs may kill it. |
| Background mode | Foreground service + persistent notification + STOP button + in-app "MIC LIVE / DISABLE". Boot option posts a notification only (Android 14+ forbids starting mic services at boot). |
| Tool-calling agent | OpenAI-style tools; Anthropic converted internally. Confirmation dialog before screen capture, accessibility reads/taps, project creation, builds, installs, memory writes. In background mode these are auto-declined. |
| Camera | CameraX preview, photo, flash, front/back, self-timer, saved moments, AI describe / ask / image-to-code (vision model required), on-device OCR (Latin script only). **Video capture: not implemented.** |
| AI MOMENT | User-triggered capture with visible countdown. **Scheduled / background capture is intentionally not implemented** (Android blocks it and it would be covert). |
| Screen understanding | MediaProjection (one frame per consent) + OCR + LLM reasoning. Secure/DRM windows capture blank. Optional AccessibilityService: read visible text (skips password fields), tap by text. |
| App control | List/search/launch/favorites/recents, settings pages, deep links, voice launching, "app I used last". Uses `<queries>`, no QUERY_ALL_PACKAGES. Android does not allow arbitrary app switching or reading other apps' usage without special access. |
| File search | Only inside a folder you grant via the system picker. |
| Coding studio | Project store, file tree, editor with basic highlighting, mini terminal (not a shell), AI generate/edit/explain via JSON file edits, templates (HTML, Android, Python, React, Java), ZIP export/share, sandboxed HTML preview (JS on, network and file access blocked). **Python/Java/React are not executed on device.** |
| APK builder | Uploads project ZIP to **your build server** (`backend/build_server.py`), streams logs, downloads APK, verifies with PackageManager, records history, up to 3 AI auto-fix rebuilds. **Real compilation requires that server (JDK + Android SDK + Gradle).** If no server is set, the build fails and says so. |
| APK installer | Validates metadata, opens Android's installer (user confirms), unknown-sources prompt, share, uninstall via system UI, import APK. **No silent install.** Device-owner/enterprise silent install is not implemented. |
| Admin | Dashboard, AI/voice config, permissions center, custom commands + scheduled (notification-based) workflows, execution history, security, memory editor/export. |
| Security | PBKDF2 PIN, biometric (weak/class 2), session timeout, FLAG_SECURE option, encrypted prefs, permission audit, clear memory/history/keys, local-only crash log. |
| Memory | Room DB; add/edit/delete/clear/export/disable. Secret-looking text (keys, OTPs, passwords, card numbers) is refused. |

## Build server (optional but required for APKs)

```bash
# on a machine/VM you control with JDK 17, Android SDK (ANDROID_HOME), gradle on PATH
export PHANTOM_TOKEN='long-random-string'
python3 backend/build_server.py --port 8787
```
Put it behind HTTPS (reverse proxy / Tailscale). Enter the URL and token in Admin > AI > Build server.
**Security warning:** the server executes Gradle scripts from uploaded projects (arbitrary code). Use a
disposable VM/container and never expose it unauthenticated. The server script was not tested against a real SDK.

## Architecture

```
app/ core/ data/ ai/ voice/ camera/ automation/ coding/ apkbuilder/ admin/ security/ service/ ui/
```
MVVM-lite: `MainViewModel` (home) + composable screens; `Phantom` object is a tiny service locator;
`Agent` -> `ToolRegistry` -> Android integrations; providers behind `AiProvider`.

## Privacy rules enforced by design

No hidden camera/mic, no stealth capture, no silent installs, no hidden accessibility activation, no credential
collection, no remote control, no analytics, no unrestricted shell, AI-generated code is never run natively.
The only network calls are to the AI endpoint and the build server you configure.

## Known gaps / next steps

* Compile + fix, then device-test each module (most likely trouble spots: Compose API versions, CameraX `toBitmap`, MediaProjection on Android 14+).
* Add unit tests (ProjectStore path safety, OfflineRouter, provider JSON conversion) and Compose UI tests.
* Optional: Chaquopy for sandboxed on-device Python; streaming responses; Compose Navigation; proper hotword engine (e.g. Porcupine, needs a license key).
* Fonts: uses system typography; bundle a font (e.g. Orbitron/Rajdhani) in `res/font` for the sci-fi look.

## Cloud build (no Android Studio needed)
1. Create a GitHub repo, upload this project (keep `.github/workflows/build.yml`).
2. Actions tab > "Build PHANTOM AI APK" > Run workflow. Download `app-debug.apk` from the run's Artifacts (or `build.log` if it failed).
3. For a public download link: push a tag like `v0.1.0`; the APK is attached to the repo's Releases page.
