# Pitch for Windows 1.3.2

[Download Pitch for Windows x64](https://github.com/RishiNxp/pitch-desktop/releases/latest/download/Pitch-Windows-x64-Setup.exe) · [Release notes](https://github.com/RishiNxp/pitch-desktop/releases/latest) · [Web editor](https://rishinxp.github.io/pitch-web/)

Run the EXE and launch Pitch from Start. The per-user installer may download WebView2 if needed. Windows may warn about an unknown publisher. The signature accompanying the installer is for the Pitch updater. The installer has no Authenticode certificate.

## Update and transfer layouts

Windows 1.3.2 releases the update check when you dismiss it or open the editor. On the welcome screen choose **Install and restart**, or **Later** to keep working. Use **Save file** to back up layouts before switching apps. The portable build, installed app and web editor each keep a separate autosave. Choose **Open saved layout** in the new app to import the JSON.

## Build the shared editor

Use Node 24 with the checked-in lockfile.

~~~powershell
npm ci
npm test
npm run build
npm run dev
~~~

## Distribution

The installed Windows app uses the native release pipeline. Publish the signed installer, detached signature and latest.json together as a windows-<version> release. Verify the version-specific asset URL and signature before marking it latest. The updater depends on all three files.

This public project also supports the portable Electron build. Run **.\Build-Windows.ps1** on Windows to generate the ZIP. The portable-* tag workflow marks ZIPs as prereleases so they can never replace the installer feed. The portable app has no in-app updater.
