# NUE-WHO — Samsung SSU (Network Unlock) Package Notes

Documentation for an unpacked copy of Samsung's carrier network-unlock app
(`network_unlock.zip` → `network unlock/`). This repo holds **documentation and
read-only analysis only**. It does not contain tooling to bypass, defeat, or
spoof carrier SIM-lock enforcement.

## What the package is

| Item | Value |
|---|---|
| Package | `com.samsung.ssu` |
| Version | 1.5.71 (versionCode 157100000) |
| SDK | min 28, target/compile 36 |
| Native code | `lib/arm64-v8a/libssu-jni.so` |
| Code | single `classes.dex` (Kotlin + Firebase/GMS libs) |
| Config | `assets/SsuConfig.xml`, `assets/SsuCarrierInfo.xml` |

The app is the on-device client for **carrier-authorized** unlocking. It shows
lock state, hosts the unlock menus, receives unlock commands pushed by the
carrier backend (FCM), and registers the device with that backend.

## Layout

- `AndroidManifest.xml` — components and permissions
- `assets/SsuConfig.xml` — per-model (~180 entries), per-carrier feature flags
- `assets/SsuCarrierInfo.xml` — per-model carrier mapping and supported carriers (~23 models)
- `res/` — localized strings, layouts, drawables, `xml/ssu_*preference.xml`
- `lib/arm64-v8a/libssu-jni.so` — native helper
- `kotlin/` — Kotlin builtins metadata (not app logic)

## Components (from the manifest)

- UI: `IconMainActivity`, `unlock.MainActivity`, `unlock.SsuHelpActivity`, `unlock.SsuEmptyActivity`, `lock.SsuKeystringActivity`, `lock.SsuNetworkLock`
- Services: `service.DeviceUnlockService`, `scheduler.service.DeviceRegistReqService`, `fcm.SsuFirebaseMessagingService`
- Receivers/providers: `SsuEventReceiver` (boot and events), `SsuDynamicMenuProvider`, `provider.SsuLockStateProvider`
- Custom permissions: `com.samsung.ssu.permission.NETWORK_UNLOCK`, `com.samsung.ssu.provider`

## `SsuConfig.xml` flags

Per `<model>` → `<carrier>` code (e.g. `TMB`, `TMK`, `ASR`, `VZW`, `VPP`, `AIO`, `XAU`):

| Flag | Meaning (inferred from names; unverified against code) |
|---|---|
| `menu` (+ `perm_unlock`, `temp_unlock`) | Unlock menu shown; permanent and/or temporary unlock offered |
| `helpMenu` | Help entry shown |
| `networkPush` | Carrier may push an unlock command over the network |
| `unlockAfterBoot` | Unlock applied/evaluated after reboot |
| `showStatus` | Lock status shown to the user |
| `serviceEnable` | Service enabled for that carrier |
| `tss` | Carrier-specific (meaning unknown) |

## Legitimate unlock paths

- Request unlock from the carrier once the device meets its eligibility terms
  (paid off, account in good standing, minimum active time).
- Use the on-device Network unlock menu where the carrier has enabled it.

## Out of scope

Patching the APK or dex, forging carrier/FCM unlock messages, tampering with
lock-state providers, or any other circumvention of carrier lock enforcement.

## Open items

- Confirm flag semantics (especially `tss`) from the dex, if a review is wanted.
- Network behavior has not been reviewed.
