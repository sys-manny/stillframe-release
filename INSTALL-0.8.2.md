# Install and upgrade — Stillframe 0.8.2

1. Extract the entire Stillframe-0.8.2-win-x64 folder to a writable local NTFS or exFAT drive.
2. Keep Stillframe.exe, app and runtime-notices together. Open Stillframe.exe normally and use **Add library** to register a media folder.
3. To transfer existing data, open the earlier Stillframe copy and choose Preferences → Backup & import. Select Settings, Thumbnails, Tags and People data for a complete backup, choose a new .library file, review and select Back up and close.
4. Open the new copy. In **Backup & import**, select the archive and desired categories, review your choices, then choose **Prepare import**. You can keep browsing while Stillframe verifies and prepares the import. Review its progress at the bottom of the main window. When it is ready, choose **Import and restart**. Selected categories replace their saved data. Categories left off keep their current values. Stillframe keeps the previous complete profile for recovery.
5. If a registered media folder is missing on the new drive/PC, use Locate. The archive contains saved application data, not the original photos/videos.

Release packaging does not move, copy or purge your personal profile automatically. Existing closed-profile copying remains supported: preserve the complete app/Stillframe folder and every file/subfolder together. No Windows file association or other OS integration is installed.

## Update an existing 0.8.1 copy

Use this option with a complete 0.8.1 installation, including its `app` and `runtime-notices` folders. Use the full portable ZIP for a fresh installation.

1. Close Stillframe normally.
2. Download the [replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/Stillframe-0.8.2.exe) and check its SHA-256 against [SHA256SUMS.txt](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/SHA256SUMS.txt).
3. Rename the downloaded file to `Stillframe.exe` and use it to replace `Stillframe.exe` in your 0.8.1 folder. Keep the existing `app` and `runtime-notices` folders in place. Your libraries, settings and saved data stay in `app/Stillframe`.
4. Open `Stillframe.exe` and confirm that the app shows version 0.8.2.

## Manual tags

Select photos/videos and use **Details → Tags**. Commas separate tags. Tag names are shared across libraries; type at least three matching characters to see suggestions in Add tags or Filter tags. Tags live in the portable profile and do not modify original media.

## Docked and floating player

Select a photo to open it in the dock. Select a video to see its poster, then press **Play**. Resize the dock from its divider. Use the fullscreen or pop-out icon to move the player. The pop-out can move and resize while preserving the media aspect ratio. Hover to use the controls or return to the dock. In fullscreen, **Exit fullscreen** is next to **Pop out** in the top-right.

With browser focus, use the arrow keys to move through Grid or Column and press Space to open the selection. In fullscreen or a focused pop-out, Space toggles video playback. Tap Left or Right once to seek ten seconds or twice quickly to open the previous or next media item. For a photo, Left and Right move immediately.

## Thumbnails

Opening a photo can fill in its missing thumbnail. To generate thumbnails in the background, use **Thumbnails** and choose the folder or library scope. Right-click a video to generate its missing thumbnail or choose the frame.
