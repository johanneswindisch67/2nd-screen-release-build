# Second Screen 1.4

Use your iPad as an extended Windows display over a USB data cable. Second Screen supports rotation, touch, Apple Pencil, and optional sharing of the iPad’s camera, microphone, and speakers.

## Download

Download the files below from the [installers folder](installers/). The same packages are available from the [Second Screen 1.4 release](https://github.com/johanneswindisch67/2nd-screen-release-build/releases/tag/v1.4.0).

| File | Use |
| --- | --- |
| [`SecondScreen-1.4.0-Windows-x64-Setup.exe`](installers/SecondScreen-1.4.0-Windows-x64-Setup.exe) | Installs the Windows app and adds Desktop and Start menu shortcuts. |
| [`SecondScreen-1.4.0-iPad-unsigned.ipa`](installers/SecondScreen-1.4.0-iPad-unsigned.ipa) | Install from Windows with Sideloadly and your Apple Account. |
| [`SHA256SUMS.txt`](installers/SHA256SUMS.txt) | Contains the SHA-256 checksums of both downloads. |

Use an x64 Windows 11 PC, an iPad running iPadOS 16 or later, and a USB cable that carries data. Installing the virtual display driver requires Windows administrator access. The Windows installer is unsigned, and the iPad app is packaged for you to sign locally.

## 1. Set up Windows

1. Install the desktop iTunes and iCloud versions linked on the [Sideloadly website](https://sideloadly.io/). Desktop iTunes provides the Apple Mobile Device Service that Second Screen uses for USB. Connect and unlock your iPad. If asked, select **Trust** on the iPad and enter its passcode.
2. Open Virtual Driver Control. On the dashboard under **Display driver lifecycle**, select **Download & install** and approve the Windows prompt. After the signed **Virtual Display Driver** is online, set the virtual display count to **one** and dedicate that display to Second Screen. Leave a physical monitor selected as your Windows main display. [Virtual Display Driver setup](https://github.com/VirtualDrivers/Virtual-Display-Driver#quick-start)
3. Optional for a 4:3 iPad. In Virtual Driver Control, add **1920 × 1440 at 60 Hz** to the virtual display’s resolutions and mark it preferred. Apply the driver settings. After connecting, check the selected resolution in **Settings → System → Display**. Second Screen uses the iPad’s orientation to rotate the virtual display. [Virtual Driver Control](https://github.com/VirtualDrivers/Virtual-Driver-Control)
4. Run `SecondScreen-1.4.0-Windows-x64-Setup.exe`. To upgrade, close the running Second Screen app before launching Setup. Open **Second Screen** from the desktop shortcut, then select **Check setup** to verify Windows sees the iPad and the virtual display driver.

## 2. Install on the iPad

1. Install and open [Sideloadly](https://sideloadly.io/) on the Windows PC.
2. Keep the iPad connected by USB and unlocked. Select it in Sideloadly, load `SecondScreen-1.4.0-iPad-unsigned.ipa`, enter your Apple Account, and click **Start**. Complete any sign-in prompts in Sideloadly. Reuse the same Apple Account when updating an existing installation.
3. If prompted, turn on **Settings → Privacy & Security → Developer Mode** on the iPad. Let the iPad restart and confirm **Turn On** after it restarts. [Apple Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
4. If the iPad reports **Untrusted Developer**, open **Settings → General → VPN & Device Management** and trust the developer profile associated with the Apple Account you used. Open **Second Screen** from the iPad Home Screen. [Sideloadly troubleshooting](https://sideloadly.io/faq)

With a free Apple Account, the signature lasts seven days. Use Sideloadly to re-sign or refresh the app. [Sideloadly signing FAQ](https://sideloadly.io/faq)

## 3. Use your iPad as a second display

1. Keep the USB data cable connected and open **Second Screen** on both devices. If the Windows app is stopped, select **Start sharing**. Windows activates the virtual monitor when it connects to the iPad app.
2. Open **Settings → System → Display** on Windows. Set the virtual display to **Extend desktop to this display**, then drag its tile to match the iPad’s position beside your main monitor. Move a window over by dragging it or pressing **Win + Shift + Left Arrow** or **Win + Shift + Right Arrow**. [Microsoft multiple-monitor setup](https://support.microsoft.com/windows/how-to-use-multiple-monitors-in-windows-329c6962-5a4d-b481-7baa-bec9671f728a)
3. Turn off iPad Rotation Lock for automatic portrait and landscape switching. Tap **⋯** in the bottom-left corner of the iPad app to open settings. Touch and Apple Pencil input are on by default. Windows apps with pen support can use Pencil pressure and tilt.
4. To disconnect, select **Stop sharing** on Windows, close the iPad app, or unplug the cable.

## Optional iPad audio and camera

Install the component for each device you want to use, then open **⋯ → Devices** on the iPad to turn it on. Allow iPadOS camera and microphone access when prompted.

| iPad device | Windows component | Select in Windows or your app |
| --- | --- | --- |
| Speakers | [Virtual Audio Cable Lite](https://vac.muzychenko.net/en/download.htm) for private home use | **Line 1 (Virtual Audio Cable)** as output |
| Microphone | [VB-CABLE](https://vb-audio.com/Cable/) | **CABLE Output (VB-Audio Virtual Cable)** as input |
| Front or rear camera | [OBS Studio](https://obsproject.com/download) with Virtual Camera installed | **OBS Virtual Camera** in your video app |

Choose the front or rear camera on the iPad. Second Screen feeds the virtual camera directly. If OBS Studio is already using its virtual camera, stop the OBS virtual camera output before enabling the iPad camera.

## Troubleshooting

- **Windows is waiting for the iPad.** Unlock the iPad, accept the Trust prompt, open the iPad app, and run **Check setup** on Windows. If it reports zero USB devices, try a different data cable or USB port and check that desktop iTunes sees the iPad.
- **Windows cannot activate the virtual display.** Open Virtual Driver Control and verify that the Virtual Display Driver is installed and configured with one virtual display. Keep your physical monitor as the main display.
- **The iPad app no longer opens.** If the signature expired, use Sideloadly to sign the same IPA again with the same Apple Account.
- **An audio or camera device is missing.** Run **Check setup** in the Windows app and confirm that the relevant optional component is installed. Restart the Windows app you plan to use so it refreshes its device list.

To check a downloaded file, run this in PowerShell from the download folder and compare the result with `SHA256SUMS.txt`.

```powershell
Get-FileHash .\SecondScreen-1.4.0-Windows-x64-Setup.exe -Algorithm SHA256
Get-FileHash .\SecondScreen-1.4.0-iPad-unsigned.ipa -Algorithm SHA256
```
