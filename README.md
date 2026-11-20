# HomeFlix releases

Downloads for **HomeFlix**, a self-hosted, Netflix-style media server for your own movies, TV shows, music and more.

**[⬇ Latest release](https://github.com/Vengali-2k26/homeflix-releases/releases/latest)**

| File | For |
|---|---|
| `HomeFlix-x.y.z-Windows.zip` | Windows 10/11. Unzip, run `Setup-HomeFlix.bat` once, then `Start-HomeFlix.bat`. |
| `HomeFlix-x.y.z-LinuxMint.tar.gz` | Linux Mint, Ubuntu and Debian (64-bit PC). Extract, then `sudo ./install.sh`. |
| `HomeFlix-x.y.z-Linux.tar.gz` | Other Linux distributions (Fedora, Arch, openSUSE, Raspberry Pi OS…). Extract, then `sudo ./install.sh`. |
| `HomeFlix-x.y.z-Android.apk` | The Android app (phones, tablets, Android TV). Your server also offers it under Account → Android app. |
| `HomeFlix-x.y.z.hfupdate` | One-click update file. Servers install it themselves from Admin → Updates; you don't need to download it. |
| `latest.json` | What servers check to find out whether a new version exists. |

## Updating

From version 1.7.0 on, HomeFlix checks this page by itself. Admins see **Update available** in the bottom-left corner, then install it with one click from **Admin → Updates**. A backup is made first, and if the new version doesn't start, the previous one comes back automatically.

Updates are signed: a server only installs `.hfupdate` files signed with the HomeFlix release key.

Upgrading from 1.6.x or older: install 1.7.0 once by hand as shown in the table above. Your users, libraries and watch history are kept.
