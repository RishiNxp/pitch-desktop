# Pitch Windows Desktop

[Download Pitch for Windows x64](https://github.com/RishiNxp/pitch-desktop/releases/latest/download/Pitch-Windows-x64-Setup.exe)

Run the installer, then launch Pitch from the Start menu.

**Already using the portable ZIP?** In your existing Pitch app, click **Save file** before switching. In the installed app choose **Open saved layout** and select the JSON. Existing JSON files also open directly. Your portable version keeps its own autosave.

Future updates appear on the welcome screen. Choose **Install and restart** or **Later**. You can continue working offline. [Windows release details](https://github.com/RishiNxp/pitch-desktop/releases/latest)

## Legacy portable Electron build

Use Windows and Node.js 22.12 or newer. Clone this repository, install dependencies, run the logic checks, and build the portable ZIP:

~~~powershell
git clone https://github.com/RishiNxp/pitch-desktop.git
cd pitch-desktop
npm ci
npm test
.\Build-Windows.ps1
~~~

For the legacy ZIP workflow, commit and push your changes to **main**, then push a new, unused version tag. For example:

~~~sh
git add -A
git commit -m "Describe the desktop update"
git push origin main
git tag v1.1.2
git push origin v1.1.2
~~~

The version tag starts the Windows packaging workflow. After it succeeds, the new ZIP appears on the [releases page](https://github.com/RishiNxp/pitch-desktop/releases). Use the next unused tag for each later release. You need write access to the repository to push to it.

## Build from source without packaging

~~~sh
npm ci
npm run dev
~~~

