# 7 Dogs

An end-to-end encrypted messenger for Android, built around one idea: **a message stays locked until you personally open it.**

Register with a username only. No email, no phone number, no contact upload. Messages arrive as ciphertext blocks; tapping one asks for your fingerprint (or your device password) before it decrypts, and only then does the plaintext exist on screen.

Inspired by the comms device in the film *7 Dogs* — a small sealed box that only shows encrypted code, and whose content is only readable by the person holding it.

Three ways to open a message: **your face** (on-device face recognition), **your fingerprint or device password**, or **a fallback passphrase**.

| Identity | Directory | Locked message |
| --- | --- | --- |
| ![identity](docs/01-identity.png) | ![directory](docs/02-directory.png) | ![locked](docs/03-chat-locked.png) |

| Unlock sheet | After biometric unlock |
| --- | --- |
| ![unlock](docs/04-decrypt-sheet.png) | ![open](docs/05-chat-open.png) |

## What it does

- **End-to-end encryption.** Every message is sealed with ECDH P-256 (ephemeral-static) → HKDF-SHA256 → AES-256-GCM, and signed with ECDSA P-256 so the recipient can prove who wrote it. The relay only ever stores ciphertext.
- **Manual decryption.** Incoming messages render as `0x…` ciphertext. Tapping one opens the unlock sheet; nothing decrypts until the unlock succeeds.
- **Face unlock, on the device.** You enrol your face once in the app (front camera, three frames). Every unlock runs MobileFaceNet (TensorFlow Lite) on the detected face and compares the 192-number embedding against the ones stored on this phone. No face image is stored and nothing is uploaded anywhere. Measured on real portraits: same person in a different photo scored 0.788, rotations 0.83–0.94, and eleven different people scored 0.359 or lower. The accept threshold is 0.60. Liveness requires movement between frames plus texture checks — it rejects a static photo in the common case, but it is a heuristic, not a certified anti-spoofing system.
- **Fingerprint / device password.** Through `BiometricPrompt`, with a Keystore key created with `setUserAuthenticationRequired(true)` — the hardware enforces the check.
- **Images.** Send a photo like any message: it is encrypted the same way, opens in a viewer, and has a reverse-image-search button (Google Lens / TinEye / Yandex). The app never uploads to a server of ours; it saves the image to your gallery and hands it to the share sheet, then opens the engine you picked.
- **Username-only identity.** Keys are generated on the device on first launch. There is no account server, no email, no password reset, no directory sync.
- **Search by username.** The relay answers prefix lookups with public keys only.
- **Dark console UI.** Phosphor green + cyan on near-black, monospace codes, Arabic-first RTL layout.
- **No infrastructure required.** One phone can host the relay itself (Network sheet → استضف) and the others join over the same Wi-Fi. For internet use, run the included Node relay anywhere and point the app at `host:port`.

## Install

1. Download `SEVEN.apk` from the [latest release](../../releases/latest).
2. Allow install from unknown sources when Android asks.
3. Open SEVEN, pick a username, keep or change the generated fallback passphrase, tap **توليد المفاتيح والدخول**.

Requires Android 9 (API 28) or newer and a device with a fingerprint or face sensor for the biometric path (the passphrase always works as a fallback).

## Connect two phones

- **Same Wi-Fi:** open the Network sheet (long-press the header title), tap **استضف** on one phone — it shows `192.168.x.x:7777` — then on the other phone enter that address and tap **اتصل**.
- **Over the internet:** run the relay on any host with Node 18+:

```bash
node relay/hub.js      # TCP :7777 for the app, WebSocket :7778 for the desktop harness
```

then point every phone at `your-host:7777`.

## Security model, plainly

- Message content and signing keys never leave the device in usable form. The relay sees usernames, public keys, ciphertext envelopes and timestamps.
- The private key is stored three times, each wrapped differently: by an Android Keystore key that requires device authentication (biometrics / device credential), by an app-bound Keystore key used only after an on-device face match, and by a key derived from your passphrase (PBKDF2-HMAC-SHA256, 120k iterations). The biometric path is hardware-enforced; the face path is a software gate over an app-bound key — a deliberate trade so face unlock works on phones without a secure face sensor.
- Transport to a remote relay is plain TCP: the payloads are already encrypted, but connection metadata (which username talks to which, and when) is visible to the network. Run the relay behind TLS if that matters to you.
- This is a personal project, not an audited product. Don't use it as your only channel for anything where a mistake is life-changing.

## Layout

```
app/                Android sources (no third-party dependencies)
  java/io/seven/dogs/   MainActivity (WebView shell + bridge), Vault (Keystore), Crypto7, NetClient, HubServer
  assets/web/           the entire UI: index.html, style.css, app.js, bridge.js, fonts.css
relay/hub.js        standalone relay (TCP + WebSocket, no dependencies)
harness/            desktop harness: runs the same UI in Chrome against the real relay
tools/build-apk.sh  aapt2 + javac + d8 + apksigner build, no Gradle needed
tools/interop/      Java ↔ WebCrypto interoperability test
```

## Build

```bash
# JDK 17 + Android SDK platform 34 and build-tools 34.0.0
export SDK=/path/to/android-sdk JAVA_HOME=/path/to/jdk17
./tools/build-apk.sh        # → build/SEVEN.apk
```

## Notes

- The Android shell is deliberately dependency-free (platform APIs only: `WebView`, `BiometricPrompt`, `AndroidKeyStore`, `javax.crypto`), which keeps the APK under 150 KB and the build reproducible with plain SDK tools.
- The screenshots above come from running the real UI and the real crypto path in Chrome through the desktop harness. The APK is built, signed and signature-verified, but it has not been run on a physical Android device in this environment.
