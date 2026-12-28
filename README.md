<p align="center"><img src="assets/stillframe-hidden-s.svg" width="88" alt="Stillframe Hidden S logo"></p>
<h1 align="center">Stillframe 0.8.2</h1>
<p align="center">Browse, organize, and review photos and videos in their existing folders.</p>
<p align="center">
  <a href="https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/Stillframe-0.8.2-win-x64.zip"><strong>Download for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="INSTALL-0.8.2.md">Getting started</a>
  &nbsp; · &nbsp; <a href="https://github.com/sys-manny/stillframe-release/issues">Report a problem</a>
</p>
<p align="center"><a href="https://slint.dev/"><img src="assets/made-with-slint.png" width="118" alt="Made with Slint"></a></p>

## Windows testing build

[Try Stillframe 0.8.3-r6](https://github.com/sys-manny/stillframe-release/releases/tag/v0.8.3-r6) for automatic thumbnails while browsing, startup progress in the footer, and portable JSON backups. Use a separate test folder. **0.8.2 remains the stable download.**

[Installation](INSTALL-0.8.3-r6.md) · [Prerelease notes](RELEASE-0.8.3-r6.md) · [Testing checksums](SHA256SUMS-0.8.3-r6.txt)

## Light and dark modes

| Light | Dark |
| --- | --- |
| [![Stillframe Grid in light mode with the Orchid accent](assets/stillframe-076-grid-light.png)](assets/stillframe-076-grid-light.png) | [![Stillframe Grid in dark mode with the Orchid accent](assets/stillframe-076-grid.png)](assets/stillframe-076-grid.png) |

In **Preferences → Theme**, choose **Light**, **Dark**, or **System** to follow Windows. Both views show the same photos from the disposable demo library. These theme examples were captured in 0.7.6. Current versions use the Hidden S logo and Source Sans 3.

### Accent colors

Under **Preferences → Accent**, choose **Sage**, **Arctic**, **Rose**, or **Orchid**. Each accent works in both themes.

<img src="assets/stillframe-076-accents.png" width="392" alt="Stillframe Accent menu showing Sage green, Arctic blue, Rose pink, and Orchid purple">

## Latest 0.8.2 update

- **Keep browsing during profile import.** Review a `.library` backup, select the categories, and choose **Prepare import**. Stillframe verifies and prepares the import in the background. Choose **Import and restart** when it is ready. Your current profile stays in use until restart.
- **Find Exit fullscreen next to Pop out.** Both controls are in the top-right of the fullscreen player.

## Media browsing and playback

- **Keep browsing while media is open.** Photos open in the resizable Details dock on selection. Videos show a saved poster or placeholder until you press Play. Fullscreen and the borderless pop-out are available from the dock.
- **Use the wider seek bar.** The dock, fullscreen, and pop-out use the available width with a small gap before the timestamp. The bar stays in place as the timestamp grows.
- **Play through the displayed order.** Playback follows the sorted and filtered view, including subfolders when shown. The dock's title, selection, and Details can advance with the next item.
- **Fill in missing thumbnails as you browse.** Opening a photo can save its missing thumbnail, while valid saved thumbnails and manually chosen video frames are reused. Generate thumbnails in bulk for a folder or library, or use a video's context menu.
- **See progress during thumbnail preparation.** The footer updates while files are checked, and eligible NTFS and exFAT cache validation records are saved in batches.

## What's new since 0.7.2

- **People.** Stillframe uses YuNet to detect faces and OpenFace with SFace to suggest groups. Click a stack's count badge to open or close it in place. Compare suggested matches using source photos with face outlines, and ignore unwanted detections such as reflections.
- **Browsing.** Staggered Grid uses saved dimensions to size cards early. It keeps recently viewed thumbnails in memory and preloads the next screen.
- **Portable startup.** Open `Stillframe.exe` directly. The splash shows startup progress while the app opens.
- **Format support.** The viewer and thumbnail generator handle more JPEG, PNG, and WebP files, including the reported JPEGs with extra data after the first complete image.

## Photo viewer

Use the browser to select a photo while the dock is open. Previous and Next move through the current media order. Fit, zoom, pan and rotation are available in the player.

<img src="assets/stillframe-076-viewer.png" alt="Stillframe photo viewer with a car at sunset, zoom controls, and the folder filmstrip" width="1200">

*Earlier photo-viewer screenshot from the disposable demo library. The current viewer opens next to the browser.*

## Run the portable app

1. [Download the ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/Stillframe-0.8.2-win-x64.zip) and extract the entire archive to a writable folder.
2. Open `Stillframe.exe`.
3. Choose **Add library** to register a media folder.

To upgrade, use **Preferences → Backup & import** in your existing copy. Select **Settings**, **Thumbnails**, **Tags** and **People data** for a complete profile, save a `.library` archive, then select it in the new copy, review the categories, and choose **Prepare import**. Keep browsing while Stillframe prepares the import. When it is ready, choose **Import and restart**. Original media stays in its folders. Closed-profile copying is also supported: preserve the complete `app/Stillframe` folder with all files/subfolders together.

[Getting started](INSTALL-0.8.2.md) · [Release notes and known limits](RELEASE-0.8.2.md) · [SHA-256 checksums](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/SHA256SUMS.txt)

The portable app supports writable local NTFS and exFAT drives that Windows reports as fixed.

Already running a complete Stillframe 0.8.1 copy? You can use the [replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.2/Stillframe-0.8.2.exe) and keep your current profile in place. Follow the [executable-only upgrade instructions](INSTALL-0.8.2.md#update-an-existing-081-copy).

## Previous releases

Earlier downloads are available on the [Releases page](https://github.com/sys-manny/stillframe-release/releases). See the 0.8.1 [installation guide](https://github.com/sys-manny/stillframe-release/blob/v0.8.1/INSTALL-0.8.1.md) and [release notes](https://github.com/sys-manny/stillframe-release/blob/v0.8.1/RELEASE-0.8.1.md). The 0.8.0 [installation guide](https://github.com/sys-manny/stillframe-release/blob/v0.8.0/INSTALL-0.8.0.md) and [release notes](https://github.com/sys-manny/stillframe-release/blob/v0.8.0/RELEASE-0.8.0.md) are archived at that tag.

## License and runtime source

Stillframe is free for personal, noncommercial use under the [Stillframe Personal Use License](LICENSE). Media and face processing run locally.

0.8.2 ships with the same playback DLLs as the 0.7.2 public release. [Corresponding playback runtime source](https://github.com/sys-manny/stillframe-release/releases/download/v0.7.2/Stillframe-0.7.2-playback-runtime-source.zip)
