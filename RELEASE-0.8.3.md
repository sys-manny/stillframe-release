# Stillframe 0.8.3 for Windows x64

[Portable ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3-win-x64.zip) · [Replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3.exe) · [SHA-256 checksums](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/SHA256SUMS.txt) · [Installation and upgrade guide](https://github.com/sys-manny/stillframe-release/blob/v0.8.3/INSTALL-0.8.3.md)

## What changed

- **Browse beside the player.** Click once to select an item and see its details. Double-click a photo or video in Grid or Column, or click its preview in Details, to open it. Videos start playing immediately.
- **Keep your place.** The preview expands from its top-right corner into a resizable player. Drag the divider to change its width. Select other items or browse another folder without replacing the open media. Hover over the player for controls. Choose **Close** or press **Esc** in the side-by-side view to return to Details.
- **See thumbnails as you scroll.** Stillframe checks for saved previews first, preserves manually chosen video frames and fills in missing thumbnails for eligible files in view. The footer shows progress during startup and browsing.
- **Rename batches with a preview.** Check the filename, numbering and extensions before applying a rename. Staggered Grid shows cards while it reads image dimensions after a refresh.
- **Choose what to back up.** In **Preferences → Backup & import**, select Settings, Thumbnails, Tags or People data for a portable JSON backup. Windows can also import existing `.library` backups. Keep separate copies of your original photos and videos.

## Upgrading

The ZIP starts with a clean profile. Users of complete Windows 0.8.2 and 0.8.3-r6 packages can replace just the executable after closing the app and making a backup. The runtime and notices are unchanged.

## Known limits

- This release provides an unsigned Windows x64 application. No macOS binary is included.
- A first check of older thumbnail records can take time on a large external drive. Follow progress in the footer.
- AVIF is unsupported. Manual tags apply to photos and videos.
- Visual duplicate review compares photos. Exact review compares file bytes. Review matches before recycling files.
- Backups may contain private thumbnail images and metadata. Keep them private. Verify any transfer between platforms before retiring the original profile.

[Personal use license](https://github.com/sys-manny/stillframe-release/blob/v0.8.3/LICENSE) · [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip)
