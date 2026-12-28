**English** | [Русский](README.ru.md) | [Українська](README.ua.md)

# s3d-desktop

A console wizard for Windows that sets up access to your indexd (storage on the Sia network) through
s3d and rclone. You answer a few questions, and the program does the rest.

The program installs one of two s3d builds, as you choose in the wizard:

- **fork** (the default): the s3d published at https://github.com/MainQuestion/s3d-smart-autopilot (the newest release, including pre-releases). Its Smart upload and download modes work with the indexd of the same project; with another indexd, it behaves in the standard way.
- **upstream**: the original s3d from https://github.com/SiaFoundation/s3d (the newest v0.3 release), for the official indexd, for example sia.storage.

Both are downloaded with checksum verification.

> **Pre-release.** Version 0.1.0 is the first public build. Try it on a separate test machine first and do
> not make it the only copy of your data.

## What you get

- the `S3dService` service: s3d, an S3 gateway to your indexd;
- the `RcloneMountService` service: the bucket appears in Explorer as a drive (for example `S:`);
- the `Rclone Sync Task` task (optional): copies a chosen folder into the bucket on a schedule;
- the `S3d Backup Task` task: a daily copy of the s3d database;
- a daily schedule of database snapshots on the Sia network, and restoring the database from a snapshot;
- a `check` command that tells what works and what does not.

Interface languages: English, Russian, Ukrainian.

## Requirements

- Windows 10 or Windows Server 2016 or newer, 64-bit; PowerShell as administrator;
- an account in your indexd (for upstream, the official one, for example sia.storage), its address and access to its web interface;
- internet access during installation (about 40 MB are downloaded).

## Quick start

1. Download `s3d-desktop-v0.1.0-windows-amd64.zip` and `SHA256SUMS.txt` from
   [Releases](../../releases) and check the file:

   ```powershell
   Get-FileHash .\s3d-desktop-v0.1.0-windows-amd64.zip -Algorithm SHA256
   ```

2. Unzip it, open PowerShell as administrator in that folder and run:

   ```powershell
   .\s3d_desktop.exe install
   ```

3. After installation the full user guide is in the `docs` folder next to the program
   (`user_guide.en.txt`, `user_guide.ru.txt`, `user_guide.ua.txt`).

Release notes for each version are in the [docs](docs) folder.

## License

The program is free to use and to distribute unchanged. The source code is not published. There is no
warranty. See `LICENSE.txt` in the release archive.
