# YMOR V3.7.6.8 — Fix unresolved restartEndedPlaybackIfNeeded in benchmark player

## Diagnosis from the latest GitHub Actions log
- Native Opus compilation succeeds for both `arm64-v8a` and `armeabi-v7a`; each completes all 149 Ninja steps and links `libopusV2JNI.so`.
- `:shared:compileAndroidMain` succeeds.
- The build then fails during `:androidApp:compileDebugKotlin` at `androidApp/src/main/kotlin/com/metrolist/android/playback/ExoPlaybackPlayer.kt:3686` because `ExoPlaybackBenchmarkPlayer.play()` calls `restartEndedPlaybackIfNeeded()` but that private helper belongs to the separate `ExoPlaybackPlayer` class.

## Change in this package
- Added a private `restartEndedPlaybackIfNeeded()` helper inside `ExoPlaybackBenchmarkPlayer` itself.
- When the benchmark ExoPlayer reaches `Player.STATE_ENDED`, the helper resets tracked seekable sources to position zero and calls `exo.seekToDefaultPosition()` before `exo.play()`.
- The main `ExoPlaybackPlayer` helper and regular playback behavior remain unchanged.
- The previous Opus/CMake workflow fixes and shared-module recognition callback fix are retained.

## Verification and remaining limitation
- Static source check confirms the benchmark class now declares the helper in its own scope before calling it, and the old unresolved reference is no longer unresolved by scope.
- The last GitHub Actions log confirms native Opus and `shared` Kotlin compilation now pass; the remaining compile failure is this single Android Kotlin reference.
- This environment does not have the Gradle 9.8.2 distribution cached, and network access to `services.gradle.org` is not available, so a new local Gradle compile could not be run here.
- The package is source + workflow, not a prebuilt APK. Confirm the final build through GitHub Actions.
- The duplicate `WRITE_EXTERNAL_STORAGE` manifest warning is unrelated and non-fatal.
