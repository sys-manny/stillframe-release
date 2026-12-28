# Install Stillframe 0.8.3 for Windows x64

## New installation

1. Download the [complete portable ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3-win-x64.zip) and compare its SHA-256 hash with [SHA256SUMS.txt](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/SHA256SUMS.txt).
2. Extract the entire ZIP into a writable local folder. Keep `app` and `runtime-notices` next to `Stillframe.exe`. The portable app supports NTFS and exFAT volumes that Windows reports as fixed.
3. Open `Stillframe.exe` and choose **Add library**. To restore data, use **Preferences → Backup & import**. Add the destination libraries before matching folders from a portable backup.

## Update an existing copy

Use the [replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/Stillframe-0.8.3.exe) with a complete Windows 0.8.2 or 0.8.3-r6 installation. For other versions, use the complete ZIP in a new folder.

1. Make a backup and close Stillframe normally. Keep the previous executable for rollback.
2. Verify the downloaded file against [SHA256SUMS.txt](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3/SHA256SUMS.txt). Its SHA-256 is `2E367D3E6DD5786E0B4837AABA829312724ADD8B835632EF82058D643B1E1F15`.
3. Rename the download to `Stillframe.exe` and replace only that file. Leave `app` and `runtime-notices` in place. The existing profile is in `app/Stillframe`.
4. Open Stillframe and confirm that the sidebar reads 0.8.3. Check your libraries and saved thumbnails before removing your backup.

The Windows executable is unsigned. To check a download in PowerShell, run `Get-FileHash -Algorithm SHA256 .\Stillframe-0.8.3.exe` from its download folder. For the complete package, substitute the ZIP filename.
