# Install Stillframe 0.8.3-r6

This Windows x64 prerelease is for testing. [Stillframe 0.8.2](https://github.com/sys-manny/stillframe-release/releases/tag/v0.8.2) remains the stable release.

## Test in a separate folder

1. Download the [portable ZIP](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/Stillframe-0.8.3-r6-win-x64.zip). Compare its SHA-256 hash with the entry in [SHA256SUMS.txt](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/SHA256SUMS.txt).
2. Extract the entire ZIP to a new writable local folder. Keep `app` and `runtime-notices` next to `Stillframe.exe`.
3. Open `Stillframe.exe` and choose **Add library**. Use a small test folder first. You can import saved data from **Preferences → Backup & import**.

## Replace the executable in a complete Windows test copy

The runtime files match Stillframe 0.8.2 and the earlier Windows 0.8.3-r6 build. Back up your profile before replacing a build. Keep a separate copy of the old executable.

1. Close Stillframe normally. Download the [replacement executable](https://github.com/sys-manny/stillframe-release/releases/download/v0.8.3-r6/Stillframe-0.8.3-r6.exe) and verify its checksum.
2. Rename it to `Stillframe.exe` and replace only that file. Leave `app` and `runtime-notices` in place. The portable profile is in `app/Stillframe`.
3. Open the program. If you already ran r6, use the executable checksum to identify this revision.

The executable SHA-256 is `D4D20820C99C669B7A3D4CE2FFF9F35E7CE68763FFEDA25214DA371CAF4E6375`.
