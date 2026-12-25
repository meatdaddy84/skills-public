---
name: android-agy-deploy
description: Scaffold, build, refactor, and auto-deploy Android apps (Kotlin, Jetpack Compose, Material 3) using a hybrid local AI (lm_bionic_bridge.py) and Google Antigravity CLI (agy) workflow, pushing APKs directly to the user's Pixel 10 Pro XL over Tailscale ADB.
---

# Android App Builder & Tailscale Auto-Deploy (Local AI + `agy` + ADB)

Use this skill whenever the user asks to create a new Android app, add features to an existing Android project, fix a bug, or push a hotfix APK to their Pixel 10 Pro XL.

## Environment Constants
- **Projects Root:** `E:\AndroidProjects\<AppName>`
- **Local AI Bridge:** `lm_bionic_bridge.py` (`http://127.0.0.1:1234/v1`, 600s timeout, `8192` max tokens, `"reasoning_effort": "low"`)
- **Antigravity CLI:** `"$HOME/.local/bin/agy"`
- **Target Device (Tailscale ADB):** `100.101.62.64:5555`
- **Debug APK Output:** `app\build\outputs\apk\debug\app-debug.apk`

## Workflow

### 1. Prepare Directory & Specification
- For a new app, create `E:\AndroidProjects\<AppName>`.
- Write a detailed `spec.txt` inside the project folder before invoking a coding backend.
- Always include these non-negotiable standards in `spec.txt`:
  - **Stack:** Kotlin, Jetpack Compose, Material Design 3 (dark-first modern UI), MVVM with StateFlow.
  - **Unique Package ID:** Use `com.meatdaddy84.<appname_lowercase>` so apps install side-by-side without overwriting each other.
  - **Real APIs Only:** Never generate fake, mock, or placeholder data unless explicitly requested. Wire real Android system APIs and runtime permission requests on launch.
  - **Privileged Actions (if needed):** Use a **Shizuku `UserService`** (AIDL bound via `Shizuku.bindUserService`) with `dev.rikka.shizuku:api`, `dev.rikka.shizuku:provider`, and `rikka.shizuku.ShizukuProvider` registered in `AndroidManifest.xml`. Surface errors in a toast or snackbar—never silently swallow failures.

### 2. Smart Routing: Local AI (`lm_bionic_bridge.py`) vs. Antigravity (`agy`)
Choose the coding backend based on scope before editing files:

- **Use Local AI (LM Studio via `lm_bionic_bridge.py`) when:** the task touches **1 file** (or independent single-file additions under ~2,500 tokens each), such as adding a Compose UI card/widget, tweaking colors or layout, writing a helper/parser class, or fixing an isolated bug.
  - Split multi-file independent additions into one ~2,500-token bridge call per file.
  - If LM Studio is offline or the generated code fails Gradle twice, automatically escalate to `agy`.

- **Use Antigravity (`agy`) when:** scaffolding a brand-new Android project, modifying `build.gradle.kts` / `AndroidManifest.xml` / Shizuku AIDL bindings, doing cross-file refactors, or resolving complex Gradle build errors.
  - Run `agy` inside the project directory with file-write permissions enabled so it does not stall unattended:
    ```bash
    cd "E:/AndroidProjects/<AppName>" && "$HOME/.local/bin/agy" --print "$(cat spec.txt)" --mode accept-edits --print-timeout 15m 2> agy_run.log
    ```

### 3. Build & Fix Loop
Verify the project compiles cleanly into an installable APK:
```bash
cd "E:/AndroidProjects/<AppName>" && ./gradlew assembleDebug --no-daemon
```

- Parse ` BUILD (SUCCESSFUL|FAILED) `. On **FAILURE**, capture `stderr` and relevant Kotlin file snippets, then request fixes from the same backend that generated the code.
- Loop max **3 iterations**; if still failing, escalate to the other backend or ask the user.
- On **SUCCESS**, verify the APK exists at `app\build\outputs\apk\debug\app-debug.apk`.

### 4. Pair, Install, and Launch over Tailscale ADB
Push the APK directly to the user's Pixel 10 Pro XL:

1. **Ensure the Tailscale ADB session is active:**
   ```bash
   adb pair 100.101.62.64:34497 349781  # one-time, keeps pairing
   adb connect 100.101.62.64:5555
   adb devices -l
   ```

2. **Install/reinstall APK:**
   ```bash
   adb -s 100.101.62.64:5555 install -r "E:\AndroidProjects\<AppName>\app\build\outputs\apk\debug\app-debug.apk"
   ```

3. **(Optional) Launch the activity:**
   ```bash
   adb -s 100.101.62.64:5555 shell am start -n com.meatdaddy84.<appname_lowercase>/.MainActivity
   ```

Report the last ADB `stdout` back to the user (e.g., `Success` or `Failure [INSTALL_FAILED_VERSION_DOWNGRADE]`).

## Rules
1. Never overwrite an existing project without asking. Use timestamps or ask for confirmation.
2. Always prefer **real system APIs** over mocks/fakes. If the API needs runtime permissions, request them on app launch with `ActivityResultContracts`.
3. Surface **exact shell stderr** to the user—never hide errors behind fallbacks.
4. If `agy` stalls (no output >5 min), check `agy_run.log` or escalate to the local bridge.
5. All APKs go to the **Pixel 10 Pro XL** at `100.101.62.64:5555` via Tailscale ADB.
