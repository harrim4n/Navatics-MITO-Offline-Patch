# Navatics MITO — Offline Recovery Patches (decompile → patch → sign → install)

Navatics went bankrupt and shut down its cloud. The Navatics app needs that
cloud to log in and to prove ownership of your drone, so the app — and the
hardware — stopped working. These patches make the app run with **no cloud** and
re-register your base + drone to a 32-byte owner ID that this app controls.

This repo contains **only the patches** (unified diffs) and this guide. It does
**not** contain the Navatics app or any of its code — you supply the original
APK yourself and apply the patches to it locally.

See [`README.md`](README.md) for a one-line summary of each patch.

---

## 0. Which APK to use

| | |
|---|---|
| App | **Navatics MITO** — package `com.navatics.app` |
| Version | **0.4.2** (versionCode **59**) |
| Native code | `arm64-v8a`, `armeabi-v7a` (**ARM only — will not run on an x86 emulator**) |
| minSdk | 21 (Android 5.0+) |
| SHA-256 | `28a57100dda5dd1f75a096b98a6b6c76dc987e573870ac70e5acf7449bb219f0` |

The patches were made against exactly this build (the `Navatics_0.4.2` APK
distributed on APKPure). Check the SHA-256 of your copy to be sure it matches; a
different build/version may shift line numbers (see
[Troubleshooting](#troubleshooting)).

---

## 1. Tools you need

Install these (versions I used in brackets — others usually work, but **the
apktool version affects the smali output**, so prefer this one for a clean apply):

- **apktool** [`3.0.3`] — decode/rebuild the APK. <https://apktool.org>
- **Android SDK build-tools** — provides `zipalign` and `apksigner` [`0.9`].
- **adb** (platform-tools) [`1.0.41`] — install on the phone.
- A **JDK** — provides `keytool` (to make a signing key) and runs apktool.
- `patch` or `git` — to apply the patch files.

Throughout, `apktool` means `java -jar apktool.jar` if you run it from a jar.
Assume you have cloned this repo to a folder referred to below as
`$PATCHES` (the folder containing the `.patch` files and this guide):

```bash
PATCHES=/path/to/this/repo
```

---

## 2. Decode the APK to smali

Put your original `Navatics_0.4.2` APK somewhere and decode it:

```bash
apktool d Navatics_0.4.2.apk -o work/smali
```

This produces `work/smali/` containing `smali/`, `smali_classes2/` (the app is
multidex), `res/`, `AndroidManifest.xml`, etc. The patches target files under
`smali/` and `smali_classes2/`.

> Tip: `cd work/smali && git init && git add -A && git commit -m pristine`
> gives you a clean baseline you can diff against and reset to.

---

## 3. Apply the patches

From **inside the decoded directory** (`work/smali`), apply all four **in
order**:

```bash
cd work/smali
for p in "$PATCHES"/0*.patch; do patch -p1 < "$p"; done
```

or, equivalently, with git:

```bash
cd work/smali
git apply "$PATCHES"/01-offline-account-login-bypass.patch
git apply "$PATCHES"/02-offline-auth-triggers.patch
git apply "$PATCHES"/03-ownership-rebind-verify.patch
git apply "$PATCHES"/04-offline-dive-log-user.patch
```

Each patch prints the files it touches. No `.rej` (reject) files should appear.
Each `.patch` file starts with a plain-English `WHAT THIS PATCH DOES` header
explaining every change before the diff.

### 3a. (Optional) Customize the owner ID

**You do not need to edit anything — the patches work on any MITO as-is.**
The drone serial used for the one-time re-bind is read from the device itself at
runtime (the app's own `SPDevice.curSn` field), so there is nothing unit-specific
to set.

The only value you *could* change is the **owner UID**,
`navaticsrepair000000000000000001` — the ID this app claims the hardware under.
Any value works as long as it is **exactly 32 bytes (32 ASCII characters)** (the
firmware rejects any other length) and you keep it consistent. It appears in
`SPRc.smali`, `SPDevice.smali`, and the `$HEAL` / `$REBIND` files; edit the
`.patch` files (search for the string) or the smali after applying if you want a
different one.

---

## 4. Rebuild, align, and sign

### 4a. Rebuild the APK

```bash
apktool b work/smali -o work/Navatics_patched_unsigned.apk
```

### 4b. Make a signing key (once — then KEEP it forever)

```bash
keytool -genkeypair -v \
  -keystore navatics-repair.keystore \
  -alias navatics -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass navatics -keypass navatics \
  -dname "CN=Navatics Repair"
```

> **Keep this keystore safe.** Android identifies an app by its signature. Every
> future update must be signed with the **same** keystore, or the phone will
> refuse to install it over the existing one. (Password here is `navatics` — use
> your own if you prefer.)

### 4c. Align and sign

```bash
zipalign -p -f 4 work/Navatics_patched_unsigned.apk work/Navatics_aligned.apk

apksigner sign \
  --ks navatics-repair.keystore --ks-pass pass:navatics --key-pass pass:navatics \
  --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true \
  --min-sdk-version 21 \
  --out Navatics_0.4.2_patched.apk \
  work/Navatics_aligned.apk

apksigner verify -v Navatics_0.4.2_patched.apk   # should say "Verified ... true"
```

You now have `Navatics_0.4.2_patched.apk` — the installable app.

---

## 5. Install on the phone

1. **Remove any existing Navatics app first.** If the official app (different
   signature) is installed, the patched one won't install over it:
   ```bash
   adb uninstall com.navatics.app   # ignore "not installed"
   ```
   (Or uninstall it from the phone's app drawer.)

2. **Install the patched APK:**
   ```bash
   adb install -r -d Navatics_0.4.2_patched.apk
   ```
   No adb? Copy the APK to the phone and tap it in a file manager; allow
   "install from unknown sources" when prompted.

3. **Grant permissions** (the app needs them for the camera/video feed and
   won't prompt cleanly on first run):
   ```bash
   for p in ACCESS_FINE_LOCATION ACCESS_COARSE_LOCATION CAMERA RECORD_AUDIO \
            READ_EXTERNAL_STORAGE WRITE_EXTERNAL_STORAGE NEARBY_WIFI_DEVICES; do
     adb shell pm grant com.navatics.app android.permission.$p 2>/dev/null
   done
   ```
   (Or just tap **Allow** on the prompts when you first Start Diving.)

---

## 6. First run

1. Connect the phone to the base/controller (USB) and power on the buoy.
2. Open the app → **CONNECT** → wait for **CONNECTED**.
3. Tap **START DIVING** → you get the live camera view + telemetry.

On the **first** connect the app re-binds the base and drone to your 32-byte
owner UID (one write to their non-volatile memory), using the serial the drone
reports over the link as the rebind authorisation. That binding **persists** —
every connect after that just verifies it, with no further writes. If the drone
is ever factory-reset, the app re-binds it automatically on the next connect.

---

## Troubleshooting

- **A patch reports "Hunk FAILED" / creates `.rej` files.** Your smali differs
  from what the patches expect — almost always a different **apktool version** or
  a different **APK build**. Use apktool `3.0.3` and the exact APK in section 0.
  As a last resort, apply with fuzz: `patch -p1 --fuzz=3 < patch`, then inspect
  the result.
- **`apksigner: command not found`.** It lives in the SDK build-tools, e.g.
  `~/Android/Sdk/build-tools/<ver>/apksigner`. Same for `zipalign`.
- **Install fails: `INSTALL_FAILED_UPDATE_INCOMPATIBLE` / signature mismatch.**
  An app with the same package but a different signature is installed. Uninstall
  it first (section 5 step 1).
- **Install fails: `INSTALL_FAILED_NO_MATCHING_ABIS`.** You're on an x86
  device/emulator. This app is ARM-only; use a real ARM phone.
- **App opens but says "device not activated" / won't connect.** You're running
  the **stock** app, or patch 3 didn't apply. Reinstall the patched APK.
- **Connected but black / no video.** Make sure the buoy is powered and you
  tapped **START DIVING** (the live feed is a separate screen), and that the
  camera/location permissions are granted (section 5 step 3).

---

## How it works (reference)

The drone platform under Navatics is **SenseThink/SensePlay**. Ownership is
enforced in the **base and drone firmware** via a 32-byte owner UID in NVM, over
the radio link — not in the app. Verify/rebind error codes: `9` = wrong UID
length, `15` = not owner, `5` = not activated, `0`/`12` = owner. The cloud used
to supply the real owner UID; since it's gone and unrecoverable, the fix
re-binds both devices to a UID we control using the SDK's local `ChangeUid`
(no network), authorised by the device's own serial which it broadcasts over the
link (so no serial is hard-coded in the patch). The four patches, in layers:

1. remove the dead-cloud **account/login** gates,
2. let **authentication fire** with no cloud user,
3. **present + bind** the 32-byte owner UID (verify-first, self-healing),
4. supply a **local offline user** so the per-account screens (Dive Log,
   Profile, Media Library) work without a cloud login.

Each patch file documents its own smali changes in its header.

---

## Legal

These are patch files (diffs) for right-to-repair of hardware you own, published
so other owners of an abandoned, orphaned device can keep using it. They contain
**no** Navatics/SensePlay code — only the changes. You must obtain the original
app yourself and apply the patches to your own copy. No affiliation with or
endorsement by Navatics or SensePlay is implied.
