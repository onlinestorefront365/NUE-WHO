# NUE-WHO

Unpacked Samsung SSU network-unlock app, `network unlock/`.

| | |
|---|---|
| Package | `com.samsung.ssu` |
| Version | 1.5.71 (157100000) |
| SDK | min 28, target 36 |
| Native | `lib/arm64-v8a/libssu-jni.so` |
| Code | `classes.dex` |
| Config | `assets/SsuConfig.xml` (per model/carrier flags), `assets/SsuCarrierInfo.xml` (model→carrier map) |

## Components

- Activities: `IconMainActivity`, `unlock.MainActivity`, `unlock.SsuHelpActivity`, `unlock.SsuEmptyActivity`, `lock.SsuKeystringActivity`, `lock.SsuNetworkLock`
- Services: `DeviceUnlockService`, `DeviceRegistReqService`, `SsuFirebaseMessagingService`
- Receiver/providers: `SsuEventReceiver`, `SsuDynamicMenuProvider`, `SsuLockStateProvider`
- Permissions: `com.samsung.ssu.permission.NETWORK_UNLOCK`, `com.samsung.ssu.provider`

## SsuConfig.xml flags

`menu` (`perm_unlock`, `temp_unlock`), `helpMenu`, `networkPush`, `unlockAfterBoot`, `showStatus`, `serviceEnable`, `tss`. Carrier codes: TMB, TMK, ASR, VZW, VPP, AIO, XAU.
