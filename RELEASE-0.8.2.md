# Stillframe 0.8.2

**Windows x64 · Portable ZIP · Free for personal, noncommercial use**

- **Browse while Stillframe prepares an import.** Review the backup, pick the categories to restore, and choose **Prepare import**. Stillframe verifies and prepares the selected data while your current library remains open. Track progress in the main window and choose **Import and restart** once the import is ready. The previous complete profile is retained for recovery.
- **Exit fullscreen from the top right.** The **Exit fullscreen** button is beside **Pop out** in the fullscreen player for photos and videos.

## Upgrade

For a fresh installation, extract the complete ZIP and open **Stillframe.exe**. To transfer saved data, create a `.library` backup in your current copy. Open **Preferences → Backup & import** in the new copy, choose the backup and categories, and prepare the import. Choose **Import and restart** once it is ready. [Getting started](INSTALL-0.8.2.md)

For a complete 0.8.1 installation, close Stillframe normally and replace `Stillframe.exe` with the [replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/Stillframe-0.8.2.exe). Rename the download to `Stillframe.exe` before copying it into the existing folder. Keep `app` and `runtime-notices` in place so your saved data stays with the app.

## Known limits

- AVIF is unsupported. Visual duplicate review compares photos. Exact duplicate review compares file bytes. Recycling requires Windows Recycle Bin support.
- Tags apply to photos and videos. Review suggested People stacks and visual duplicate candidates before acting.
- Back up or import profiles using ordinary writable local NTFS or exFAT storage. Backups exclude original media.
- The executable is unsigned. Cloud-managed libraries, export and conversion, and duplicate acceleration remain deferred.

## Third-party runtime source

Playback DLLs match the 0.7.2 release. [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip) and third-party notices are available. The ZIP contains runtime, font, and model notices. The release checksums cover the application ZIP, replacement executable, and corresponding-source ZIP.
