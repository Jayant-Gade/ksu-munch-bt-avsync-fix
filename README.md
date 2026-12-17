# Munch HOS4 BT A/V Sync Fix

A minimal KernelSU / KowSU / Magisk module that fixes the ~250ms Bluetooth audio/video sync lag on HyperOS 4 port ROMs (`OS4.0.24.0.XKKCNXM`) for POCO F4 (`munch`).

## What It Does

Sets a single property via `system.prop` (`resetprop` at `post-fs-data`):

```ini
audio.deep_buffer.media=false
```

## Installation

1. Download `munch_bt_avsync_fix.zip` from Releases (or zip the contents of this repo).
2. Open **KowSU / KernelSU / Magisk Manager → Modules → Install**.
3. Select the `.zip` and reboot.

## Verify

```sh
getprop audio.deep_buffer.media
# expected: false
```

## Uninstall

Disable or remove the module in your root manager and reboot. Since it only overrides one prop via `system.prop`, it has zero bootloop risk.
