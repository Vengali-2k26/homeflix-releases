# HomeFlix releases

Downloads for **HomeFlix**, a self-hosted, Netflix-style media server for your own movies, TV shows, music and more.

## HomeFlix is now Streamertail

From version 2.0.0, HomeFlix is called **Streamertail**. New downloads are at **[lignumware/streamertail-releases](https://github.com/lignumware/streamertail-releases)**.

If you already run HomeFlix 1.7.0 or newer, there is nothing to download: open **Admin → Updates** and install 2.0.0 with one click. Your users, libraries, watch history, settings and license are kept, and later updates come from the new address by themselves.

## Last version under the old name: 1.14.0

- [Windows](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Setup.exe)
- [Linux Mint / Ubuntu / Debian](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-LinuxMint.tar.gz)
- [Other Linux](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Linux.tar.gz)
- [Android app](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.13.0/HomeFlix-1.13.0-Android.apk)
 (1.13.0; no Android changes in 1.14.0)
- [Roku app](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Roku.zip) ([how to install](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Roku-INSTALL.txt))
- [Samsung TV app](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Samsung.zip) ([how to install](https://github.com/Vengali-2k26/homeflix-releases/raw/main/downloads/1.14.0/HomeFlix-1.14.0-Samsung-INSTALL.txt))

Older versions are in the [downloads](downloads) folder.

Each version has its own folder under `downloads/`.

| File | For |
|---|---|
| `HomeFlix-x.y.z-Setup.exe` | Windows 10/11 (from 1.14.0). Run it and follow the steps. If Windows says it does not recognise the app, choose More info, then Run anyway. |
| `HomeFlix-x.y.z-Windows.zip` | Windows, 1.13.0 and older. Unzip, run `Setup-HomeFlix.bat` once, then `Start-HomeFlix.bat`. These copies still update with one click. |
| `HomeFlix-x.y.z-LinuxMint.tar.gz` | Linux Mint, Ubuntu and Debian (64-bit PC). Extract, then `sudo ./install.sh`. |
| `HomeFlix-x.y.z-Linux.tar.gz` | Other Linux distributions (Fedora, Arch, openSUSE, Raspberry Pi OS…). Extract, then `sudo ./install.sh`. |
| `HomeFlix-x.y.z-Android.apk` | The Android app (phones, tablets, Android TV). Your server also offers it under Account → Android app. |
| `HomeFlix-x.y.z-Roku.zip` | The Roku app. Install it with Roku's developer mode; see `HomeFlix-x.y.z-Roku-INSTALL.txt`. |
| `HomeFlix-x.y.z-Samsung.zip` | The Samsung TV app (2017 and newer). Sign and install it with Samsung's Tizen Studio; see `HomeFlix-x.y.z-Samsung-INSTALL.txt`. |
| `HomeFlix-x.y.z.hfupdate` | One-click update file. Servers install it themselves from Admin → Updates; you don't need to download it. |
| `latest.json` (top folder) | What servers check to find out whether a new version exists. |

## License

From 1.12.0, HomeFlix has a 30-day free trial with everything switched on. After that, add a license key in **Admin → License**. Without one, watching keeps working, but only 2 accounts can sign in, Live TV, AI subtitles, phone copies, offline downloads and off-site backups switch off, and one-click updates pause.

## Updating

From version 1.7.0 on, HomeFlix checks this page by itself. Admins see **Update available** in the bottom-left corner, then install it with one click from **Admin → Updates**. A backup is made first, and if the new version doesn't start, the previous one comes back automatically.

Updates are signed: a server only installs `.hfupdate` files signed with the HomeFlix release key.

Upgrading from 1.6.x or older: install 1.7.0 once by hand as shown in the table above. Your users, libraries and watch history are kept.
