Open **Settings** to manage playback, downloads, privacy, and your local library. On a short portrait screen, open **More → Settings**.

## History and search

- **Settings → Library** controls playback history. Pausing recording stops new plays and position updates. Existing activity stays in the library until you remove it.
- **Settings → Search** lets you pause or clear recent searches. Live suggestions send partial search text to YouTube while you type. Keep them off for local suggestions only.
- **Settings → Playback** controls session restore. Remembering a queue and remembering the last item are separate choices.

Recent searches remain on this device. Before clearing shared activity, review [what sync shares](https://github.com/anthology-app/android/wiki/Sync-with-Desktop#choose-what-to-share).

## Storage

**Downloads & storage** manages saved files. **Cache & buffering** controls artwork, metadata, and playback buffers. To keep media offline, use [Downloads](https://github.com/anthology-app/android/wiki/Downloads). Clearing app data in Android system settings can remove your local library and pairing.

## Backups

1. Open **Settings → Library**.
2. Turn on **Include history in exports** if you want listening history and playback positions in the file.
3. Choose **Export library** and save the JSON document somewhere private. Keep a copy outside the device before replacing it.
4. On the destination device, open **Settings → Library → Import library** and select the file.

Import merges records and keeps existing local data when there is a conflict. A backup excludes media files, download folders, recent searches, and pairing secrets. Download media again on the new device and pair it separately. Imported changes may sync under your current sharing controls.

## Optional community services

These controls are in **Settings → Playback → YouTube extras**. Each service is off by default.

| Option | What it does | What it sends |
| --- | --- | --- |
| SponsorBlock | Marks segments. Choose Off, Prompt, or Auto for each category. The highlight button is optional. | A partial video hash to sponsor.ajay.app |
| DeArrow titles | Shows community titles. Use **Show original** on a video to see the original metadata. | A partial video hash to sponsor.ajay.app |
| DeArrow thumbnails | Shows community-selected frames. | A partial video hash to sponsor.ajay.app and video IDs and timestamps to dearrow-thumb.ajay.app |
| Return YouTube Dislike | Shows estimated public dislike counts separately from your feedback. | The video ID to returnyoutubedislikeapi.com |
