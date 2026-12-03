# JAVIS_AUDIT.md (baseline, 3 Dec 2026)

Source: fork of AbuZar-Ansarii/Jarvis (MIT). Default branch `master`. Working branch: `claude/javis-completion`.

## Verified facts
- Flutter app (Dart SDK ^3.12.2) with Kotlin Android host layer (android/app, kotlin/com/privateagent/private_agent).
- Voice uses `speech_to_text ^7.4.0` + `flutter_tts ^4.2.5`; overlay uses `flutter_overlay_window`; Shizuku API is a dependency.
- Upstream README claims: accessibility control, always-on wake word, floating bubble, dual HUD, air gestures, radar, Code Black, Telegram control, Hermes memory (SOUL/USER/AGENT.md), Ollama support at 127.0.0.1:11434.

## NOT verified (README claims only)
- Every feature above. Nothing has been built, run or tested by us yet.
- Upstream README documents a Google Speech Services dependency for hands-free recognition; devices without Google speech services may fail.
- Ollama at 127.0.0.1 only works if Ollama runs on the same phone (e.g. Termux). It is not bundled.

## Retired / do not use
- GitHub Models retired 30 Jul 2026. No GitHub token route exists for free inference.

## Next
1. First CI build: record analyze/test/build logs.
2. Fix build errors found in logs.
3. Diagnose voice on the real device after the first APK installs.
