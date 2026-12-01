# adbgui - Android Device Control from Your Desktop

![Language](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0078D6?logo=windows&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Win32-1f6feb)
![Size](https://img.shields.io/badge/Size-334%20KB-2ea043)
![License](https://img.shields.io/badge/License-MIT-yellow)

adbgui is a small desktop app that controls Android devices over ADB without
touching the command line. It scans your network, connects to a device on
TCP port 5555, installs and uninstalls apps, browses and transfers files,
reads device information, and reboots the device - all from one window.

It is a single native Windows program written in C (Win32 API, no GTK, no
Python, no Electron). The whole app is about **334 KB**, and it ships with its
own `platform-tools` folder, so there is nothing to install and nothing to
configure.

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [How it works](#how-it-works)
- [Buttons reference](#buttons-reference)
- [Project files](#project-files)
- [Source files](#source-files)
- [Installation](#installation)
  - [Windows](#windows)
  - [Linux](#linux)
- [First run](#first-run)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Credits](#credits)

---

## About

adbgui is a front-end for the Android Debug Bridge. Any device that exposes
ADB over TCP - Android TV boxes, TV sticks, phones and tablets with wireless
debugging turned on - shows up in its device list, and every button in the app
is just a well-formed `adb` command with a GUI on top.

The app keeps three things simple:

1. **One folder, no installer.** `adbgui.exe` plus the `platform-tools` folder
   it lives next to. Copy the folder, double-click the exe, done.
2. **One log pane.** Every adb command and its output is printed at the bottom
   of the window, so you can always see what actually happened.
3. **One settings file.** Your theme choice and (if you ever need it) the path
   to another `adb.exe` are stored in `%APPDATA%\adbgui\config`.

Windows 7 or newer (64-bit), or any Linux desktop. On Linux the app ships as
an AppImage with its own adb and GTK libraries, so there is nothing to
install.

---

## Features

- **Network scan** - finds every host on your subnet, marks the ones that have
  ADB open on TCP 5555, and puts them at the top of the list.
- **Connect by IP** - a device the scan cannot see (direct LAN cable, another
  subnet, a VM, a VPN) can be reached by typing its IP and pressing Enter.
- **ADB Connect** - `adb connect IP:5555`, then reads `ro.product.model` and
  shows the device name in the list. Double-clicking a row does the same.
- **Disconnect** and **`adb devices -l`** built in.
- **Shell box** - run any `adb shell` command on the selected device.
- **Install APK** - file chooser, `adb install -r`.
- **Installed Apps** - list, live filter, "include system apps" toggle,
  multi-select uninstall (with an automatic `pm uninstall --user 0` fallback
  for system apps), and the version of an app when you double-click it.
- **Backup APK** - copies an installed APK from the device to your PC.
- **Freeze / Unfreeze** - `pm disable-user` / `pm enable`: an app stops running
  and leaves the launcher, but nothing is deleted, so it can always come back.
- **Files** - browse device folders, push files (button or drag-and-drop),
  pull selected files or a whole folder.
- **Dashboard** - model, Android version, SDK, build, kernel, ABI, CPU cores,
  CPU temperature, uptime, RAM bar, storage bar, Wi-Fi SSID, interface, IP,
  MAC and screen resolution, refreshed every 4 seconds.
- **Power menu** - reboot, reboot to recovery, reboot to bootloader, power off.
- **App Tracking** - prints the foreground package name whenever it changes.
- **Dark / light theme** - covers the whole window, dialogs and popup menus,
  and is remembered between runs.

---

## How it works

| Task | How adbgui does it |
|---|---|
| Find the subnet | `GetBestRoute()` for the default interface, `GetAdaptersAddresses()` for its IPv4 address and prefix |
| Wake the hosts | a UDP packet to every address, so Windows fills its ARP cache |
| Read the host list | `GetIpNetTable()` - the ARP cache, no admin rights needed |
| Detect ADB | non-blocking `connect()` + `WSAPoll()` on TCP 5555, 250 ms timeout |
| If the ARP cache is empty | the scan probes TCP 5555 on every address of the subnet instead |
| Connect by IP | `adb connect IP:5555`, added to the list and selected |
| Freeze an app | `adb shell pm disable-user --user 0 PKG` (`pm enable` to undo) |
| Run adb | `CreateProcess()` on the bundled `adb.exe` - `cmd.exe` is never used, so paths with spaces, `&`, `%` and quotes are safe |
| Parse the output | plain C, no dependencies |
| The interface | native Win32 controls, owner-drawn buttons, worker threads that post results to the window |

---

## Buttons reference

| Button | What it does |
|---|---|
| **Scan Network** | Scans your subnet and fills the device list. |
| **ADB Connect** | Connects to the selected device and reads its model name. |
| **Disconnect** | `adb disconnect` from the selected device. |
| **Install APK** | Pick an `.apk` and install it with `adb install -r`. |
| **Installed Apps** | Package list, filter, uninstall, backup APK, freeze/unfreeze. |
| **ADB devices only** | Hides hosts that do not have ADB open. |
| **Dark theme** | Switches between the dark and light interface; remembered. |
| **adb devices -l** | Prints the connected device list into the log. |
| **Files** | Opens the device file browser. |
| **Dashboard** | Opens the live device information window. |
| **Power** | Reboot, reboot to recovery, reboot to bootloader, power off. |
| **IP field + Connect** | Connects to a device IP typed by hand; Enter works too. |
| **Locate ADB...** | Points the app at another `adb.exe`, if you have one elsewhere. |
| **App Tracking** | Prints the foreground package name into the log. |
| **Shell box + Run** | Runs any `adb shell` command on the selected device. |
| **Double-click a row** | Same as ADB Connect. |

---

## Project files

| File | Purpose | Created when |
|---|---|---|
| `adbgui.exe` | The application. Single file, no installer. | You extract the ZIP |
| `platform-tools\adb.exe` | The ADB command line tool the app drives. | You extract the ZIP |
| `platform-tools\AdbWinApi.dll` | Required by `adb.exe`. | You extract the ZIP |
| `platform-tools\AdbWinUsbApi.dll` | Required by `adb.exe`. | You extract the ZIP |
| `README.txt` | Quick start and troubleshooting. | You extract the ZIP |
| `%APPDATA%\adbgui\config` | Theme and the adb path, if you picked one. | First run |

---

## Source files

The Windows build lives in `win/`. Every file is plain C:

| File | Purpose |
|---|---|
| `win/main_win.c` | Main window: scan, connect, shell box, power menu, app tracking. |
| `win/apps_win.c` | Installed Apps window: filter, uninstall, backup. |
| `win/files_win.c` | Device file browser: browse, push, pull, drag-and-drop. |
| `win/dash_win.c` | Device Dashboard window. |
| `win/scan_win.c` | ARP based subnet scan and ADB port probe. |
| `win/adb_win.c` | Finds `adb.exe` and runs it with `CreateProcess()`. |
| `win/args.c` | Command line splitting and quoting for `adb.exe`. |
| `win/parse_win.c` | Parses `ls -la` and the dashboard output. |
| `win/ui_win.c` | Theme, fonts, owner-drawn buttons, list views. |
| `win/util_win.c` | Strings, UTF-8, config file. |
| `win/test_parse.c` | Self-test for the parsers and the command line builder. |

---

## Installation

### Windows

**1. Download the ZIP**

Download **`adbgui-1.0.1-win64.zip`** from the releases page. Inside is one
folder:

```
adbgui-win64\
    adbgui.exe
    platform-tools\        adb.exe, AdbWinApi.dll, AdbWinUsbApi.dll, ...
    README.txt
```

**2. Extract it**

Right-click the ZIP -> **Extract All**, or use 7-Zip / WinRAR. Put it anywhere,
for example `Documents\adbgui`.

Keep the folder together: `adbgui.exe` uses the `adb.exe` that sits inside
`platform-tools\` right next to it. Do not move the exe out on its own and do
not delete `platform-tools`.

**3. Run it**

Double-click **`adbgui.exe`**. No installation, no runtime, no DLLs to
download - the app is a single 334 KB file plus the adb tools it drives.

If Windows shows *"Windows protected your PC"*, click **More info -> Run
anyway**. That appears because the exe is new and not code-signed yet.

**4. Turn on ADB on the device**

The device must accept ADB over the network (TCP port 5555) and be on the same
Wi-Fi / LAN as your PC.

### Linux

**1. Download the AppImage**

Download the latest **`adbgui-1.x.x-linux-x86_64.AppImage`** from the releases
page. The `1.x.x` is the version number, for example
`adbgui-1.0.1-linux-x86_64.AppImage`.

**2. Make it executable**

Open a terminal in the folder where you downloaded it and run:

```bash
chmod +x adbgui-1.x.x-linux-x86_64.AppImage
```

**3. Run it**

Double-click the file and choose **Run** (in some file managers you first have
to allow "Execute" in the file's properties), or start it from a terminal:

```bash
./adbgui-1.x.x-linux-x86_64.AppImage
```

The AppImage carries its own `adb` and all the GTK libraries, so nothing has to
be installed on your system. If your distribution does not have FUSE, run it
like this instead:

```bash
./adbgui-1.x.x-linux-x86_64.AppImage --appimage-extract-and-run
```

---

## First run

1. Click **Scan Network**. It takes 5-10 seconds on a normal home network. The
   log shows what it found:

   ```
   Scan: this PC 192.168.1.7/24  (254 hosts to check)
   Scan: 5 host(s) in the ARP table
   Scan: found 1 device(s) with ADB open
   ```

2. Rows with **ADB** in the last column are devices you can connect to.
   Double-click one (or select it and press **ADB Connect**).

3. The device name appears in the list and the log shows `connected to
   192.168.1.x:5555`. From here **Installed Apps**, **Files**, **Dashboard**,
   **Power** and the **Shell box** all work on that device.

4. Everything the app does is printed in the log pane at the bottom of the
   window - commands, output, errors.

---

## Troubleshooting

- **"adb.exe not found"** - the `platform-tools` folder is missing or was
  moved. Put it back next to `adbgui.exe`, or click **Locate ADB...** and pick
  `platform-tools\adb.exe`.
- **Windows Firewall prompt on the first scan** - allow it on **Private
  networks**. The scan only sends UDP probes and tries TCP 5555 inside your own
  subnet.
- **The device list stays empty** - the device is on another network, or ADB
  over TCP is not enabled on it. The log tells you whether the scan saw hosts
  at all.
- **"Connect failed"** - wrong IP, the device is asleep, or ADB is off. Some
  boxes show a confirmation dialog on the device screen; accept it.
- **"unauthorized" in the log** - accept the *"Allow debugging"* dialog on the
  device, then press **ADB Connect** again.
- **"Windows protected your PC"** - the exe is not code-signed; click
  **More info -> Run anyway**.
- **Testing inside a VM or under Wine** - the scan may see no hosts because
  the virtual network hides them. The log will say the ARP cache is empty and
  the app will probe TCP 5555 directly instead.

---

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 adbgui contributors

See the [LICENSE](LICENSE) file for the full license text.

## Credits

Built with the [Android platform-tools](https://developer.android.com/tools/releases/platform-tools)
(`adb`), the native Win32 API, and [mingw-w64](https://www.mingw-w64.org) for
the Windows build.
