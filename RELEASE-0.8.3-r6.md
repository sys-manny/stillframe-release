# Stillframe 0.8.3-r6 for Windows x64

**Testing release** · [Stable release 0.8.2](https://github.com/sys-manny/stillframe-release/releases/tag/v0.8.2) · [Personal use license](https://github.com/sys-manny/stillframe-release/blob/v0.8.3-r6/LICENSE)

### What to try

- Open a library and watch the footer as Stillframe restores folders, checks saved thumbnails, and loads previews. Switch folders while the grid fills.
- Browse in Staggered Grid, Square Grid, or Column. Stillframe checks for saved previews before queuing missing thumbnails. Existing previews and manually chosen video frames take priority. Staggered Grid checks photo sizes as you browse, with a full pass for dimension sorting.
- Try **Preferences → Backup & import** with portable JSON backups for Settings, Thumbnails, Tags, and People data. You can also import older Windows `.library` backups. Keep your original backup and media.

### Downloads

[Complete portable ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/Stillframe-0.8.3-r6-win-x64.zip) · [Replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/Stillframe-0.8.3-r6.exe) · [SHA-256 checksums](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/SHA256SUMS.txt)

Use a separate folder for testing. Extract the complete ZIP before opening **Stillframe.exe**. The replacement executable requires a complete matching Windows runtime. [Installation and upgrade instructions](https://github.com/sys-manny/stillframe-release/blob/v0.8.3-r6/INSTALL-0.8.3-r6.md)

### Known limits

The Windows executable is unsigned. A first lookup for older thumbnail records can still take time on a large external drive. Performance on large exFAT libraries and cross-platform profile transfers still need live testing. This release includes Windows x64 downloads only.

The ZIP includes third-party notices and uses the existing playback runtime. [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip)
