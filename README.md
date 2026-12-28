# Message Window

All the messages in a window with tabs.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Message-Window/releases/latest) · [Manual in PDF](manual/Message-Window-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=downloads)

![Message Window](images/message-window.png)

## Install and use, in short

1. Download [`Message-Window-Quick.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRMSG` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Message Window** gathers the frequency, the private chats and the notices in one window.

### What it is for

- Send text to the right aircraft with one click.
- See in yellow what you have not read yet.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Message-Window/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Message-Window-Quick.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Message-Window-Setup.exe`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Message-Window.zip`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Message-Window.dll`](https://github.com/pmlgdfp/Message-Window/releases/latest/download/Message-Window.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Message-Window-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Message Window** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Message-Window-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Message-Window-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Message-Window.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way the received messages window of TopSky stays closed at the start.

| File | Where | What to type |
|---|---|---|
| `TopSkySettingsLocal.txt` (TopSky folder) | At the top | `Window_MsgIn=0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Message-Window.dll**.
3. Click **Message Window** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Message-Window-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Message-Window-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Message Window**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The Message Window

![The Message Window](images/message-window-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | Tabs: **FREQ** (your frequency), **ATC** (controllers), **INFO** (notices) and one for each private chat. |
| **3** | **+** opens a new chat. |
| **4** | Yellow is what the others said. Grey is yours. |
| **5** | Where you type. The recipient appears before the text. |
| **6** | Pull to change the size. |

## Step by step

### Sending a message to an aircraft

1. Click the aircraft: on the map, in a list or on a strip.
2. Start typing. The callsign appears before the text.
3. Press <kbd>Enter</kbd>. It goes to that aircraft, on the frequency.

### Speaking to everybody

1. Click **ALL**, to the right of the text box.
2. Type and press <kbd>Enter</kbd>.

### Reading back

1. Put the mouse on the window and use the wheel.

> [!NOTE]
> In the middle of a message, the recipient only changes if you click another aircraft.

## Commands

| Command | What it does |
|---|---|
| `.LFRMSG` | Opens or closes the window. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Message-Window/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Message-Window
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
