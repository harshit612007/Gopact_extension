# GoPact Chrome Extension

Public manual-install package for the GoPact browser extension.

## Download

Download `gopact-extension-v0.1.1.zip` from this repository or the matching GitHub Release.

SHA-256:

`72254DB53649C37D6067E6D611489B5317F4DB0AF04225FF6353973A922915CF`

## Install in Chrome

1. Download and extract the ZIP file.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the extracted folder containing `manifest.json`.

Pairing and synchronization use the live GoPact application at `https://gopact.vercel.app`.

## Permissions

- `storage`: saves extension configuration and the offline activity queue.
- `alarms`: schedules background synchronization.
- `idle`: avoids counting activity while the device is idle.
- `tabs`: observes the active tab for opted-in domain tracking.
- `https://gopact.vercel.app/*`: pairs the extension and synchronizes with GoPact.

Tracking is controlled from the extension settings. Review the permissions and source package contents before installation.

This repository provides manual distribution. It is not yet a Chrome Web Store listing.
