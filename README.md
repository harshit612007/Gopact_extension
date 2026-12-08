# GoPact Chrome Extension

Public manual-install package for the GoPact browser extension.

## Download

Download `gopact-extension-v0.1.0.zip` from this repository or the matching GitHub Release.

SHA-256:

`BB0C5F5C88FAAD1849E8BB3F3B7F7C50992AB01C04A2FFF6508E89915689CEBB`

## Install in Chrome

1. Download and extract the ZIP file.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the extracted folder containing `manifest.json`.

Pairing and synchronization require an available GoPact account at `https://gopact.app`.

## Permissions

- `storage`: saves extension configuration and the offline activity queue.
- `alarms`: schedules background synchronization.
- `idle`: avoids counting activity while the device is idle.
- `tabs`: observes the active tab for opted-in domain tracking.
- `https://gopact.app/*`: pairs the extension and synchronizes with GoPact.

Tracking is controlled from the extension settings. Review the permissions and source package contents before installation.

This repository provides manual distribution. It is not yet a Chrome Web Store listing.
