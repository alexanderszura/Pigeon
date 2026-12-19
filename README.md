# Pigeon Installation Guide

Download the latest release for your device from **[Pigeon Releases](https://github.com/alexanderszura/Pigeon/releases/latest)**.

---

## Android TV / Google TV

Works on Chromecast with Google TV, Nvidia Shield TV, onn. 4K Streaming Box, Sony / TCL / Hisense Android TVs, and Android TV boxes (Android 7.0 / API 24+). The single universal APK (`Pigeon-android-tv-<version>.apk`) supports `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86`.

### Option A: Install directly on the TV using the Downloader app (Easiest)
1. On your Android TV, open the **Google Play Store** and install **Downloader by AFTVnews**.
2. Go to **Settings → Apps → Security & restrictions → Unknown sources** (or **Settings → Apps → Special app access → Install unknown apps**) and enable permission for **Downloader**.
3. Open **Downloader**, type `https://github.com/alexanderszura/Pigeon/releases/latest`, and select **Go**.
4. Scroll down to **Assets** and click **`Pigeon-android-tv-<version>.apk`** to download it.
5. When the download finishes, click **Install**, then **Open** (or find **Pigeon** on your Android TV Apps row with its TV banner).

### Option B: Install over Wi-Fi from a computer using ADB
1. Download **`Pigeon-android-tv-<version>.apk`** from [Releases](https://github.com/alexanderszura/Pigeon/releases/latest) onto your computer.
2. On your Android TV:
   - Go to **Settings → System → About** (or **Device Preferences → About**) and click **Android TV OS build** 7 times until Developer Options are enabled.
   - Go to **Settings → System → Developer options** and enable **USB debugging** (and **Network debugging** if shown).
   - Note your TV's IP address under **Settings → Network & Internet**.
3. From your computer terminal (with [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) installed):
   ```bash
   adb connect <TV_IP_ADDRESS>:5555
   adb install -r Pigeon-android-tv-<version>.apk
   ```
   *(Accept the "Allow USB debugging" prompt on your TV screen when connecting for the first time.)*

### Option C: Install via USB flash drive
1. Copy **`Pigeon-android-tv-<version>.apk`** onto a FAT32/exFAT USB drive and plug it into your TV.
2. Open any Android TV file manager (such as **File Manager +** or **FX File Explorer** from the Play Store), grant it **Install unknown apps** permission when prompted, and select the APK to install.

### Automatic Updates on Android TV
- Pigeon automatically checks `https://github.com/alexanderszura/Pigeon/releases/latest/download/android.json` on startup and every 15 minutes.
- When a new version is published, an **Update Available** dialog appears:
  - Select **Update** to download, SHA-256 verify, and install the new APK immediately.
  - Select **Later** (or press **Back**) to snooze — Pigeon will automatically start the update after 10 minutes of inactivity (never while a movie or episode is playing).
- **First-time permission prompt**: The very first time Pigeon self-updates on Android TV, Android will open **Install unknown apps** for **Pigeon**. Toggle **Allow** and press **Back** — Pigeon will automatically resume installing the already-downloaded APK.
- All subsequent updates install in-place without losing your watch history (`pigeon.db`).

### Android TV Remote Controls
- **D-Pad (Up / Down / Left / Right)**: Move focus across search keyboard, movie/show posters, episodes, and modals.
- **Center / OK**: Select button or start playback.
- **Back**: Dismiss dialogs, save playback progress and exit the player, or navigate back a screen (pressing Back on the Search home screen exits the app).
- **Screen Awake**: Android TV stays awake automatically during video playback and sleeps normally on menus.

---

## Windows (x64)

1. Download the `.exe` (NSIS) or `.msi` installer from **[Pigeon Releases](https://github.com/alexanderszura/Pigeon/releases/latest)**.
2. Run the installer and launch **Pigeon**.
3. Future updates are checked automatically via `latest.json` and installed in-app with one click.

---

## Linux Desktop (x64) & Orange Pi 4 Pro (ARM64)

### Standard Desktop / ARM64 Install
1. Download the `.deb` (Debian/Ubuntu/Armbian) or `.AppImage` package matching your architecture (`amd64` for x64, `arm64` for Orange Pi) from **[Pigeon Releases](https://github.com/alexanderszura/Pigeon/releases/latest)**.
2. Install the `.deb`:
   ```bash
   sudo apt install ./Pigeon_*.deb
   ```
   Or make the `.AppImage` executable and run it:
   ```bash
   chmod +x Pigeon_*.AppImage
   ./Pigeon_*.AppImage
   ```

### Orange Pi Appliance Launcher Setup (`/opt/pigeon`)
If you run Pigeon in kiosk/appliance mode with the auto-updating launcher:
1. Install the ARM64 `.deb` package so `/usr/bin/pigeon` is available.
2. Download `pigeon-launcher-<version>.sh` from [Releases](https://github.com/alexanderszura/Pigeon/releases/latest) to `/opt/pigeon/launcher.sh` and make it executable:
   ```bash
   sudo mkdir -p /opt/pigeon
   sudo chown "$USER:$USER" /opt/pigeon
   cp pigeon-launcher-*.sh /opt/pigeon/launcher.sh
   chmod +x /opt/pigeon/launcher.sh
   ```
3. Launch Pigeon via `/opt/pigeon/launcher.sh`. Pigeon will automatically check both `latest.json` (binary) and `device.json` (web + launcher assets) on `alexanderszura/Pigeon`.
