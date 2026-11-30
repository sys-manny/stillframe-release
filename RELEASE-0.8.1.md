# Stillframe 0.8.1

**Windows x64 · Portable ZIP · Free for personal, noncommercial use**

- **Docked viewer.** Select a photo to open it immediately beside the browser. Select a video to show its poster or placeholder, then press Play. Resize the dock or switch to fullscreen or the pop-out.
- **Wider seek bar.** The bar fills the available width in the dock, fullscreen, and pop-out. Space for the timestamp is based on the video's duration, so the seek bar stays put as the elapsed time changes.
- **Playback order and keyboard controls.** Play through folder follows the sorted and filtered browser order and includes displayed subfolders. The dock title updates as playback advances. If the playing item is still selected in the browser, the selection and Details follow. Arrow keys navigate the focused browser. In fullscreen or a focused pop-out, use Space to play or pause, tap Left or Right to seek ten seconds, or tap twice quickly to move to adjacent media.
- **Thumbnail preparation.** Open a photo to fill in a missing thumbnail and reuse valid saved thumbnails. The thumbnail job updates the footer while checking files and batches eligible saved-thumbnail checks on NTFS and exFAT. Bulk generation keeps folder and library scopes, with right-click generation and frame selection available for individual videos.
- **Browsing and Preferences.** The library button reads **Add library**. Back is disabled at a library root. **Preferences → Backup & import** still transfers settings, thumbnails, tags, and People data.

## Upgrade

Extract the complete ZIP and open **Stillframe.exe**. To bring your saved data over, create a .library backup in your existing copy, then review and import it in the new copy and restart. [Getting started](INSTALL-0.8.1.md)

## Verification

All 11 live checklist items passed for the release candidate. The checks included player controls and resize, displayed-order playback, photo and video thumbnail handling, and library thumbnail preparation. The production UI suite passed 154 tests with 2 ignored.

## Known limits

- AVIF is unsupported. Visual duplicate review compares photos. Exact duplicate review compares file bytes. Recycling requires Windows Recycle Bin support.
- Tags apply to photos and videos. Review suggested People stacks and visual duplicate candidates before acting.
- Back up or import profiles using ordinary writable local NTFS or exFAT storage. The previous complete profile is kept after import. Backups exclude original media.
- The executable is unsigned. Cloud-managed libraries, export and conversion, and duplicate acceleration remain deferred.

## Third-party runtime source

Playback DLLs match the 0.7.2 release. [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip) and third-party notices are available. The ZIP contains runtime, font, and model notices. The release checksums cover the application ZIP and the corresponding-source ZIP.
