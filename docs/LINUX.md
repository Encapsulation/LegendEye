# LegendEye on Linux

Runs through Proton: eye tracking, calibration, brows, VRChat and foveated rendering. Tested with a Bigscreen Beyond 2e and an RTX 3080: in VR on Ubuntu 24.04, installer and eye tracking also on Ubuntu 26.04, Debian 13, Fedora 45, Arch and CachyOS, and in a virtual machine on SteamOS 3.8 and Bazzite.

## Install

Plug in your headset, then run:

```sh
curl -fsSL https://github.com/Encapsulation/LegendEye/releases/latest/download/install-linux.sh | bash
```

That is everything. It installs LegendEye and GE-Proton, adds LegendEye to your applications menu, asks to set up access to the eye cameras, and takes a test picture with them. If your system has no `libv4l` (a small camera library), it offers to install that too.

- **Update:** run it again. Settings and calibrations stay.
- **Remove:** the same command with `-s -- --uninstall` after `bash`.

## Start

1. Close other eye tracking programs. Only one can use the cameras.
2. Start **SteamVR first**, then **LegendEye** from your applications menu.
3. Calibrate, and keep SteamVR open until training is done.
4. In VRChat, turn on OSC. LegendEye finds VRChat by itself.

## Face tracking

USB and Wi-Fi face cameras work. The **VIVE Facial Tracker** should work too, but it is untested with a real one: plug it in, start LegendEye from your applications menu, and on the **Face** tab set **Face source** to **VIVE model**. LegendEye then finds the tracker by itself (for the Babble model, pick it under **Face camera**). If it does not work, send the zip from About > Export logs.

## Foveated rendering

For Windows OpenXR games started from Steam with Proton.

1. Close SteamVR. In LegendEye, open **DFR** and turn on **Dynamic foveated rendering**.
2. Start SteamVR. The DFR tab shows **active in SteamVR**.
3. Press **Add a game...** and pick the game's exe, then **Copy Steam launch option**.
4. In Steam: right-click the game, Properties, Launch options, paste. Start the game.

SteamVR must be your OpenXR runtime (SteamVR Settings > OpenXR). Steam from Flatpak is not supported for this.

## No kernel patch needed

An unpatched Linux camera driver normally refuses the Beyond 2e's eye cameras. LegendEye works around that, so your kernel stays as it is.

The headset's **display** is a separate matter: depending on your distro and GPU it can need a patched kernel or NVIDIA driver, with or without LegendEye. CachyOS and Bazzite have that built in. SteamOS 3.8 does not. For others, see the [Linux VR wiki](https://vronlinux.org/docs/hardware/bigscreen-beyond/).

The installer asks about two optional steps. Both need your password:

| Step | What it does | Who needs it |
|---|---|---|
| **Camera access** | One small rule file. Lets LegendEye use the cameras, and repair them after another program blocked them | Everyone, answer yes |
| **Kernel fix** | A small kernel module, built on your PC and rebuilt at kernel updates | Only if the cameras still give no picture. The installer offers it then |

Add or remove the kernel fix yourself with `--kernel-fix` or `--remove-kernel-fix` in place of `--uninstall` above. It also lets other programs read the cameras. SteamOS and Bazzite do not take it: use the [headset firmware update](https://vronlinux.org/docs/hardware/bigscreen-beyond/) there if you ever need it.

## If something is wrong

First run this. It tells you what is missing and how to fix it:

```sh
~/.local/share/legendeye/app/legendeye.sh check
```

| Problem | Fix |
|---|---|
| Eye cameras give no picture | Unplug the headset's USB cable, plug it in again, restart LegendEye |
| No access to the cameras | Run the installer again and answer yes to camera access. Then log out and in |
| LegendEye does not see SteamVR, or no window opens | Close LegendEye, run `~/.local/share/legendeye/app/legendeye.sh stop`, start SteamVR, then LegendEye |
| VRChat not found | Turn on OSC in VRChat. With Steam from Flatpak, set Output > OSCQuery port by hand |
| Monado or WiVRn stopped working after SteamVR | SteamVR made itself the default VR runtime. Save `~/.config/openvr/openvrpaths.vrpath` before you start SteamVR, and put it back after |
| Anything else | About > Export logs, and send `~/.local/share/legendeye/legendeye.log` too |

## Not on Linux yet

- Starting LegendEye together with SteamVR
- Calibration with Monado or WiVRn (SteamVR is needed)
- openSUSE and NixOS
- Systems older than Ubuntu 24.04 or Debian 13 (glibc below 2.38), such as Ubuntu 22.04, Pop!_OS 22.04 and Debian 12
