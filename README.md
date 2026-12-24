# KILLAWATTS 3.5 PRO Firmware Releases

This repository is the public, account-free release feed for KILLAWATTS 3.5 PRO firmware.

## Release layout

- `stable.json` is the stable-channel manifest consumed by the display.
- Firmware binaries are attached to GitHub Releases as release assets.
- Release tags use semantic versions, for example `v1.0.0`.
- The firmware device must validate the manifest, hardware target, image size and SHA-256 digest before installing an image.

## Manifest contract

The initial manifest is deliberately marked unavailable until a tested firmware image is published. Do not publish placeholder or development binaries as stable.

Example:

```json
{
  "schema": 1,
  "channel": "stable",
  "product": "KILLAWATTS_35_PRO",
  "available": false,
  "version": "0.0.0",
  "release_tag": "",
  "firmware_url": "",
  "sha256": "",
  "size": 0,
  "min_bootloader": "",
  "release_notes": "No stable firmware release has been published yet."
}
```

## Safety requirements

1. HTTPS with certificate validation; never disable TLS verification.
2. Validate product/board compatibility and exact image length.
3. Verify SHA-256 before selecting the new OTA slot for boot.
4. Install only to the inactive OTA application partition.
5. Preserve NVS, user settings, Wi-Fi credentials and SD-card data.
6. Require the display to be stationary and power conditions to be suitable.
7. Confirm boot health before marking a new image valid; rollback must be verified on the actual bootloader before customer release.
8. Stable updates require explicit customer confirmation.

The ESP32-S3 partition table currently has two 3 MiB OTA application slots. The existence of these slots alone does not prove that bootloader rollback is enabled.

## Current status

Repository scaffold only. No customer-ready firmware image or OTA implementation has been released.
