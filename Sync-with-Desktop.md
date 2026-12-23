Sync is optional and off by default. Your Android library works without a computer. To connect it, keep [Anthology Desktop](https://github.com/anthology-app/desktop/wiki/Sync-with-Android) running on the same local network or VPN.

## Pair a device

1. Enable the sync host in Anthology Desktop and choose **Pair a device**.
2. On Android, open **Settings → Sync** and turn on **Sync with desktop**. Allow local network access if prompted.
3. Choose **Scan QR code** or paste the complete invitation into **Pairing code**. Choose **Pair desktop**.
4. Compare the certificate fingerprint on both screens before confirming. If they differ, cancel. Keep invitations private. Each works once and expires after five minutes.

Android initiates connections. Desktop can stay in the system tray. You can edit the library while disconnected and choose **Sync now** after reconnecting.

## Choose what to share

| Data | Behavior |
| --- | --- |
| Likes, follows, subscriptions, playlists and recommendation feedback | Shared with the paired library |
| Playback history | Enable **Share history** on both devices |
| Playback positions and watched state | Enable **Share playback progress** on both devices |
| Files, downloads, queues, caches and searches | Stay on each device |

Both activity switches start off. Clearing history can affect paired devices when history sharing is enabled. Resetting watched progress follows the progress switch.

## Reconnect or stop

If the host address changes, edit the address on the existing pairing. A changed certificate requires a new verified pairing. Use your LAN or VPN and keep the host port off the public internet.

Turn sync off to stop transfers and keep the saved pairing. **Forget pairing** removes the phone’s credentials and keeps your library. Revoke a lost phone in Desktop’s paired-device list.
