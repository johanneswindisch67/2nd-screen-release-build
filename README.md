# Second Screen 1.6

Use your iPad as an extended Windows display over a USB data cable. Second Screen supports rotation, touch, Apple Pencil, and optional sharing of the iPad’s camera, microphone, and speakers.

## Download

Download the Windows installer and the iPad app below. [Earlier versions](installers/) remain available.

| File | Use |
| --- | --- |
| [`SecondScreen-1.6.0-Windows-x64-Setup.exe`](https://github.com/johanneswindisch67/2nd-screen-release-build/raw/main/installers/SecondScreen-1.6.0-Windows-x64-Setup.exe) | Installs the Windows app, the signed virtual display driver, and the Desktop and Start menu shortcuts. |
| [`SecondScreen-1.6.0-iPad-unsigned.ipa`](https://github.com/johanneswindisch67/2nd-screen-release-build/raw/main/installers/SecondScreen-1.6.0-iPad-unsigned.ipa) | Sign and install the app with your Apple Account or your existing iPad development setup. |
| [`SHA256SUMS.txt`](installers/SHA256SUMS.txt) | Lists the SHA-256 checksums for the packages in this folder. |

Use an x64 Windows 11 PC, an iPad running iPadOS 16 or later, and a USB cable that carries data. Installing the virtual display driver requires Windows administrator access. The Windows installer is unsigned, and the iPad app is packaged for you to sign locally.

## What changed in 1.6

**Update both devices** for hardware-accelerated H.264 video over USB. Windows uses Desktop Duplication on supported displays. The iPad decodes video with VideoToolbox and renders with Metal. Two frame requests can travel in parallel so the host can start the next frame while the iPad displays the previous one.

At **1920 × 1440 in landscape**, the test iPad displayed **57.66–58.99 fps** during steady motion in a repeat test. An earlier run peaked at **59.99 fps**. These measurements come from iPad presentation timestamps. Performance varies with the PC, iPad and content.

Tap **⋯** on the iPad to check the resolution and codec. The Windows log shows the USB send rate and the iPad presentation rate separately. The app reduces capture activity on a static desktop. Older viewers and PCs without a compatible hardware encoder can use JPEG.

## 1. Set up Windows

1. Install **Apple Devices** from the Microsoft Store. Connect and unlock your iPad, accept **Trust** if prompted, and check that it appears in Apple Devices. Second Screen uses the USB component supplied by Apple Devices. [Apple Devices for Windows](https://apps.microsoft.com/detail/9NP83LWLPZ9K)
2. Close Second Screen if it is running. If you have version 1.4 or earlier, uninstall the old Windows copy first to clear its per-user shortcuts. Run `SecondScreen-1.6.0-Windows-x64-Setup.exe` and approve the Windows administrator prompt. Setup stages the signed display driver, installs its on-demand helper, and adds **Second Screen** to the desktop and Start menu. [Bundled display driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/tag/26.12.3)
3. Keep your physical monitor set as the main display. Open **Second Screen** from the shortcut and select **Check setup** to verify the USB connection and display installation.

## 2. Install on the iPad

1. Keep the iPad connected by USB and unlocked. Open `SecondScreen-1.6.0-iPad-unsigned.ipa` in your IPA signing tool, select your iPad, and sign and install the app with your Apple Account. Reuse the same account and bundle identifier when updating your installation.
2. On Windows, iLoader imports IPA files and documents Apple Devices as a USB option. If you already use Sideloadly, follow its own Windows prerequisites, then select your iPad, load the IPA, and click **Start**. [iLoader](https://github.com/nab138/iloader#how-to-use) · [Apple Devices option](https://docs.sidestore.io/docs/installation/prerequisites) · [Sideloadly](https://sideloadly.io/)
3. If prompted, turn on **Settings → Privacy & Security → Developer Mode** on the iPad. After it restarts, confirm **Turn On**. If the iPad reports **Untrusted Developer**, open **Settings → General → VPN & Device Management** and trust the developer profile associated with your Apple Account. [Apple Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) · [Developer trust help](https://sideloadly.io/faq)

With a free Apple Account, refresh the app when its seven-day signature expires. [Signing duration](https://sideloadly.io/faq)

## 3. Use your iPad as a second display

1. Keep the USB data cable connected and open **Second Screen** on both devices. If the Windows app is stopped, select **Start sharing**. Windows creates the dedicated virtual monitor when it connects to the iPad app.
2. Open **Settings → System → Display** on Windows. Drag the iPad display tile to match the iPad’s position beside your main monitor. Move a window over by dragging it or pressing **Win + Shift + Left Arrow** or **Win + Shift + Right Arrow**. [Microsoft multiple-monitor setup](https://support.microsoft.com/windows/how-to-use-multiple-monitors-in-windows-329c6962-5a4d-b481-7baa-bec9671f728a)
3. Turn off iPad Rotation Lock for automatic portrait and landscape switching. Tap **⋯** in the bottom-left corner of the iPad app to open settings. Touch and Apple Pencil input are on by default. Windows apps with pen support can use Pencil pressure and tilt.
4. To disconnect, select **Stop sharing**, close either app, or unplug the cable. Windows removes the virtual adapter when sharing ends.

## Optional iPad audio and camera

Install the component for each device you want to use, then open **⋯ → Devices** on the iPad to turn it on. Allow iPadOS camera and microphone access when prompted.

| iPad device | Windows component | Select in Windows or your app |
| --- | --- | --- |
| Speakers | [Virtual Audio Cable Lite](https://vac.muzychenko.net/en/download.htm) for private home use | **Line 1 (Virtual Audio Cable)** as output |
| Microphone | [VB-CABLE](https://vb-audio.com/Cable/) | **CABLE Output (VB-Audio Virtual Cable)** as input |
| Front or rear camera | [OBS Studio](https://obsproject.com/download) with Virtual Camera installed | **OBS Virtual Camera** in your video app |

Choose the front or rear camera on the iPad. Second Screen feeds the virtual camera directly. If OBS Studio is already using its virtual camera, stop the OBS virtual camera output before enabling the iPad camera.

## Troubleshooting

- **Windows is waiting for the iPad.** Unlock the iPad, accept the Trust prompt, open the iPad app, and run **Check setup** on Windows. If it reports zero USB devices, try a different data cable or USB port and check that Apple Devices sees the iPad.
- **Windows cannot activate the virtual display.** Check that your physical monitor is the main display. If **Check setup** reports that the display component is missing, rerun Second Screen Setup and approve the administrator prompt.
- **The iPad app no longer opens.** If the signature expired, use Sideloadly to sign the same IPA again with the same Apple Account.
- **An audio or camera device is missing.** Run **Check setup** in the Windows app and confirm that the relevant optional component is installed. Restart the Windows app you plan to use so it refreshes its device list.

To check a downloaded file, run this in PowerShell from the download folder and compare the result with `SHA256SUMS.txt`.

```powershell
Get-FileHash .\SecondScreen-1.6.0-Windows-x64-Setup.exe -Algorithm SHA256
Get-FileHash .\SecondScreen-1.6.0-iPad-unsigned.ipa -Algorithm SHA256
```

