<p align="center"><img src="assets/stillframe-hidden-s.svg" width="88" alt="Stillframe Hidden S logo"></p>
<h1 align="center">Stillframe 0.8.3</h1>
<p align="center">Browse, organize, and review photos and videos in their existing folders.</p>
<p align="center">
  <a href="https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3-win-x64.zip"><strong>Download for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="INSTALL-0.8.3.md">Getting started</a>
  &nbsp; · &nbsp; <a href="https://github.com/sys-manny/stillframe-release/issues">Report a problem</a>
</p>
<p align="center"><a href="https://slint.dev/"><img src="assets/made-with-slint.png" width="118" alt="Made with Slint"></a></p>

## What changed in 0.8.3

- **Browse beside the player.** Click once to select an item and see its details. Double-click a photo or video in Grid or Column, or click its preview in Details, to open it. Videos start playing immediately.
- **Keep your place.** The preview expands from its top-right corner into a resizable player. Drag the divider to change its width. Select other items or browse another folder without replacing the open media. Hover over the player for controls. Choose **Close** or press **Esc** in the side-by-side view to return to Details.
- **See thumbnails as you scroll.** Stillframe checks for saved previews first, preserves manually chosen video frames and fills in missing thumbnails for eligible files in view. The footer shows progress during startup and browsing.
- **Rename batches with a preview.** Check the filename, numbering and extensions before applying a rename. Staggered Grid shows cards while it reads image dimensions after a refresh.
- **Choose what to back up.** In **Preferences → Backup & import**, select Settings, Thumbnails, Tags or People data for a portable JSON backup. Windows can also import existing `.library` backups. Keep separate copies of your original photos and videos.

## Light and dark modes

| Light | Dark |
| --- | --- |
| [![Stillframe Grid in light mode with the Orchid accent](assets/stillframe-076-grid-light.png)](assets/stillframe-076-grid-light.png) | [![Stillframe Grid in dark mode with the Orchid accent](assets/stillframe-076-grid.png)](assets/stillframe-076-grid.png) |

In **Preferences → Theme**, choose **Light**, **Dark**, or **System** to follow Windows. Both views show the same photos from the disposable demo library. These theme examples were captured in 0.7.6. Current versions use the Hidden S logo and Source Sans 3.

### Accent colors

Under **Preferences → Accent**, choose **Sage**, **Arctic**, **Rose**, or **Orchid**. Each accent works in both themes.

<img src="assets/stillframe-076-accents.png" width="392" alt="Stillframe Accent menu showing Sage green, Arctic blue, Rose pink, and Orchid purple">

## Media browsing and playback

The player follows your displayed order when you open an item. Use Previous and Next to move through that order. Switch to fullscreen or pop out the player to keep it above other windows. You can also start thumbnail generation for an entire folder or library.

## What's new since 0.7.2

- **People.** Stillframe uses YuNet to detect faces and OpenFace with SFace to suggest groups. Click a stack's count badge to open or close it in place. Compare suggested matches using source photos with face outlines, and ignore unwanted detections such as reflections.
- **Browsing.** Staggered Grid uses saved dimensions to size cards early. It keeps recently viewed thumbnails in memory and preloads the next screen.
- **Portable startup.** Open `Stillframe.exe` directly. The splash shows startup progress while the app opens.
- **Format support.** The viewer and thumbnail generator handle more JPEG, PNG, and WebP files, including the reported JPEGs with extra data after the first complete image.

## Photo viewer

Double-click another photo to replace the one in the player. Previous and Next move through the current media order. Fit, zoom, pan and rotation are available in the player.

<img src="assets/stillframe-076-viewer.png" alt="Stillframe photo viewer with a car at sunset, zoom controls, and the folder filmstrip" width="1200">

*Earlier photo-viewer screenshot from the disposable demo library. The current viewer opens next to the browser.*

## Run the portable app

1. [Download the ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3-win-x64.zip) and extract the full archive to a writable folder.
2. Open `Stillframe.exe` and choose **Add library**.
3. If you have a backup, use **Preferences → Backup & import** to restore your chosen categories.

Already using a complete Windows 0.8.2 or 0.8.3-r6 package? You can [update just the executable](INSTALL-0.8.3.md#update-an-existing-copy) and keep your current profile in place.

[Getting started](INSTALL-0.8.3.md) · [Release notes and known limits](RELEASE-0.8.3.md) · [Checksums](SHA256SUMS.txt) · [Previous releases](https://github.com/sys-manny/stillframe-release/releases)

## License and runtime source

Stillframe is free for personal, noncommercial use under the [Stillframe Personal Use License](LICENSE). Media and face processing run locally.

0.8.3 ships with the same playback DLLs as the 0.7.2 public release. [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip)
