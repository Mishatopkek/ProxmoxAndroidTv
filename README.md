# Proxmox Smart TV: AMD iGPU Passthrough + Waydroid Android TV

A complete guide to building a Smart TV using Proxmox VE with AMD iGPU passthrough, running Ubuntu 25.04 and Waydroid Android TV 13 (SupeChicken's LineageOS 20 ATV build). Get 4K YouTube via SmartTube and media streaming via Jellyfin -- all from your couch with a USB remote.

> **Compatibility:** This guide should work with any AMD APU that has an integrated Radeon GPU supported by the `amdgpu` kernel driver (Ryzen 5000/6000/7000/AI series and newer). The example system uses a Ryzen AI 9 HX 370 with Radeon 890M, but the steps are the same for other AMD iGPUs -- only the PCI addresses and VBIOS ROM file will differ for your hardware.

---

## TL;DR for Experienced Users

1. Proxmox host: enable IOMMU (`amd_iommu=on iommu=pt`), load VFIO modules
2. Create Q35/OVMF VM, passthrough GPU (`hostpci0: <addr>,pcie=1,romfile=vbios_7xxx.bin,x-vga=1`) + audio device
3. Install Ubuntu 25.04, install `linux-modules-extra`, `linux-firmware`, `ubuntu-desktop-minimal`, `waydroid`
4. Download [SupeChicken's Android TV build](https://github.com/supechicken/waydroid-androidtv-builds) to `/var/lib/waydroid/images/`
5. Configure `waydroid.cfg` with GPU properties (`gbm`, `mesa`, `radeonsi`)
6. Start container, launch UI, sideload SmartTube (x86) + Jellyfin APKs via `lxc-attach` + `pm install`
7. Configure SmartTube: VP9 codec, 2160p60 quality, audio tunneling ON

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Prerequisites](#2-prerequisites)
3. [Phase 1: Proxmox Host Setup](#3-phase-1-proxmox-host-setup)
4. [Phase 2: VM Creation & GPU Passthrough](#4-phase-2-vm-creation--gpu-passthrough)
5. [Phase 3: Ubuntu 25.04 Installation & Configuration](#5-phase-3-ubuntu-2504-installation--configuration)
6. [Phase 4: Android TV Image Setup](#6-phase-4-android-tv-image-setup)
7. [Phase 5: Start Android TV](#7-phase-5-start-android-tv)
8. [Phase 6: App Installation](#8-phase-6-app-installation)
9. [Phase 7: 4K & Audio Optimization](#9-phase-7-4k--audio-optimization)
10. [Phase 8: Display & UI Polish](#10-phase-8-display--ui-polish)
11. [Phase 9 (Optional): Bluetooth Setup](#11-phase-9-optional-bluetooth-setup)
12. [Known Issues & Limitations](#12-known-issues--limitations)
13. [Troubleshooting](#13-troubleshooting)
14. [Quick Reference](#14-quick-reference)
15. [File Locations & Configuration Reference](#15-file-locations--configuration-reference)
16. [Credits & Links](#16-credits--links)

---

## 1. Project Overview

This project turns a Proxmox-based mini PC into a dedicated Smart TV appliance:

| Component | Details |
|-----------|---------|
| **Host** | Proxmox VE with IOMMU/VFIO |
| **CPU** | Any AMD APU with Radeon iGPU (example: Ryzen AI 9 HX 370) |
| **GPU** | AMD Radeon iGPU with `amdgpu` driver support (example: Radeon 890M) |
| **Guest OS** | Ubuntu 25.04 (Plucky Puffin), kernel 6.14 |
| **Android** | LineageOS 20 / Android TV 13 (SupeChicken ATV build) |
| **Container** | Waydroid 1.6.0 |
| **Apps** | SmartTube (4K YouTube, no ads), Jellyfin Android TV |
| **Display** | 3840x2160 @ 60Hz via HDMI |
| **VM Resources** | 6+ CPU cores, 12+ GB RAM (see notes below) |

> **Note on examples:** Throughout this guide, VM ID `103` and VM name `smarttv` are used as examples. Replace them with whatever ID and name Proxmox assigns to your VM. Similarly, PCI addresses like `c5:00.0` will differ on your hardware -- always use the addresses reported by `lspci` on your system.

> **Note on RAM:** The 12 GB VM allocation in this guide was based on a host with a single 16 GB stick. If you have more RAM available (e.g., 32 GB or 64 GB), allocate 16 GB or more to the VM for better performance, especially for 4K playback.

**What you get when it's working:**

- System auto-boots to Android TV home screen
- 4K YouTube via SmartTube (no ads, remote control support)
- Jellyfin media streaming
- USB remote control works natively
- GPU-accelerated video decode (VA-API: VP9, AV1, H.264, HEVC)
- HDMI audio output
- Optional: Bluetooth headphones, Home Assistant integration

---

## 2. Prerequisites

### Hardware

- AMD APU with integrated Radeon GPU supported by the `amdgpu` driver (tested with Ryzen AI 9 HX 370 / Radeon 890M, but other Ryzen APUs with Radeon iGPUs should work)
- 16+ GB system RAM (12 GB minimum allocated to VM; more is better -- 16+ GB recommended if your host has 32+ GB)
- HDMI output from the iGPU
- USB remote control (optional but recommended)
- Bluetooth adapter (optional, for wireless audio)

### Software

- Proxmox VE installed on the host
- Ubuntu 25.04 ISO for VM installation

### BIOS/UEFI Settings (on the physical host)

- **IOMMU** enabled (AMD-Vi / AMD IOMMU)
- **Above 4G Decoding** enabled
- **Resizable BAR** enabled (if available)

---

## 3. Phase 1: Proxmox Host Setup

### 3.1 Enable IOMMU

Edit `/etc/default/grub` on the Proxmox host:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt video=efifb:off"
```

Apply and reboot:

```bash
update-grub && reboot
```

### 3.2 Load VFIO Modules

Add to `/etc/modules` on the Proxmox host:

```
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
```

### 3.3 Verify IOMMU

After reboot:

```bash
dmesg | grep -i iommu
```

You should see lines confirming AMD IOMMU is enabled.

### 3.4 Identify GPU PCI Address

```bash
lspci -nn | grep -i vga
```

Note the PCI address (e.g., `c5:00.0`) and the audio controller on `c5:00.1`.

### 3.5 Verify IOMMU Group

Ensure the GPU is in its own IOMMU group (or shares only with its audio controller):

```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
    n=${d#*/iommu_groups/*}; n=${n%%/*}
    printf 'IOMMU Group %s ' "$n"
    lspci -nns "${d##*/}"
done | grep c5:00
```

### 3.6 Extract VBIOS (if needed)

For AMD iGPU passthrough, you may need a custom VBIOS ROM file. Follow the guide at [ryzen-gpu-passthrough-proxmox](https://github.com/isc30/ryzen-gpu-passthrough-proxmox) to extract the VBIOS and place it in `/usr/share/kvm/`. The guide's extraction script produces a file named `vbios_7xxx.bin` -- this is a generic name from the script, not tied to a specific GPU generation. It works for any AMD iGPU. You can rename it if you like, but all examples in this guide use the default `vbios_7xxx.bin` name.

---

## 4. Phase 2: VM Creation & GPU Passthrough

### 4.1 Create the VM in Proxmox

Create a VM with these settings:

| Setting | Value |
|---------|-------|
| BIOS | OVMF (UEFI) |
| Machine | q35 |
| CPU | host, 6+ cores |
| RAM | 12288 MB+ (12 GB minimum; 16 GB+ recommended if available) |
| VGA | none |
| EFI Disk | local-lvm, 4M |

### 4.2 VM Configuration

The key lines in `/etc/pve/qemu-server/<VMID>.conf` (e.g., `103.conf`):

```conf
bios: ovmf
machine: pc-q35-10.1
cpu: host
vga: none
efidisk0: local-lvm:vm-<VMID>-disk-0,size=4M
hostpci0: 0000:<GPU-ADDR>,pcie=1,romfile=vbios_7xxx.bin,x-vga=1
hostpci1: 0000:<GPU-AUDIO-ADDR>,pcie=1
```

For example, with VM ID 103 and GPU at `c5:00.0`:

```conf
efidisk0: local-lvm:vm-103-disk-0,size=4M
hostpci0: 0000:c5:00.0,pcie=1,romfile=vbios_7xxx.bin,x-vga=1
hostpci1: 0000:c5:00.1,pcie=1
```

**Key points:**

- `hostpci0` passes the GPU with `x-vga=1` for primary display and the custom VBIOS ROM
- `hostpci1` passes the GPU's audio controller for HDMI audio
- `vga: none` disables virtual VGA -- display output goes directly through the passed GPU
- `machine: pc-q35-10.1` is required for PCIe passthrough
- `bios: ovmf` (UEFI) is required for GPU passthrough
- The GPU typically appears as `0000:01:00.0` inside the VM (remapped from the host address)
- Replace `<GPU-ADDR>` and `<GPU-AUDIO-ADDR>` with the PCI addresses from `lspci` on your system

### 4.3 Optional Performance Tuning

```conf
cpu: host,hidden=1,flags=+pcid
numa: 1
```

Enable huge pages on the Proxmox host:

```bash
echo "vm.nr_hugepages = 4096" >> /etc/sysctl.conf
sysctl -p
```

---

## 5. Phase 3: Ubuntu 25.04 Installation & Configuration

Install Ubuntu 25.04 in the VM. During installation, create a user or set up root access. Once booted:

### 5.1 Install System Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y linux-modules-extra-$(uname -r) linux-firmware
sudo apt install -y ubuntu-desktop-minimal gnome-session wayland-protocols
sudo apt install -y pulseaudio pipewire pipewire-pulse alsa-utils pulseaudio-utils
sudo apt install -y waydroid wget curl unzip lxc
sudo apt install -y mesa-utils vainfo
```

### 5.2 Load AMD GPU Driver

```bash
sudo modprobe amdgpu
```

Make it persistent:

```bash
echo "amdgpu" | sudo tee -a /etc/modules
sudo update-initramfs -u
```

### 5.3 Verify GPU

```bash
# Check GPU is visible
lspci | grep -i vga

# Check driver is loaded
lsmod | grep amdgpu

# Check device nodes exist
ls -la /dev/dri/
```

Expected: `/dev/dri/card0` and `/dev/dri/renderD128` present.

```bash
# Check VA-API hardware acceleration
vainfo
```

Should show AMD Radeon Graphics with VP9, AV1, H.264, and HEVC decode/encode profiles.

### 5.4 Create User Account

```bash
sudo useradd -m -G video,render,audio,sudo -s /bin/bash tv
echo "tv:tv" | sudo chpasswd
```

### 5.5 Configure Auto-Login

Edit `/etc/gdm3/custom.conf`:

```ini
[daemon]
AutomaticLoginEnable = true
AutomaticLogin = tv
WaylandEnable = true
```

Reboot and verify auto-login to a GNOME Wayland session works.

---

## 6. Phase 4: Android TV Image Setup

### 6.1 Download SupeChicken's Android TV Build

This is the recommended image -- it includes a TV-optimized leanback interface, VP9/AV1 codec support, audio tunneling, Widevine L3, and built-in Google Apps.

```bash
sudo mkdir -p /var/lib/waydroid/images
cd /var/lib/waydroid/images
sudo wget "https://github.com/supechicken/waydroid-androidtv-build/releases/download/20250913/lineage-20.0-20250913-UNOFFICIAL-WayDroidATV_x86_64.zip" -O androidtv.zip
sudo unzip -o androidtv.zip && sudo rm androidtv.zip
```

**Result:** `system.img` (~1.9 GB) and `vendor.img` (~588 MB)

Verify:

```bash
ls -lh /var/lib/waydroid/images/*.img
```

> **Why this build instead of vanilla LineageOS?** The standard VANILLA build only supports AVC (H.264) codec in SmartTube, has no audio tunneling option, and lacks the TV-optimized UI. The SupeChicken ATV build adds VP9/AV1 hardware decoding, audio tunneling, the Android TV leanback interface, and built-in GApps.

### 6.2 Configure Waydroid

Create `/var/lib/waydroid/waydroid.cfg`:

```ini
[waydroid]
arch = x86_64
vendor_type = MAINLINE
system_datetime = 1757429337
vendor_datetime = 1757429337
suspend_action = freeze
mount_overlays = True
auto_adb = False
images_path = /var/lib/waydroid/images
binder = anbox-binder
vndbinder = anbox-vndbinder
hwbinder = anbox-hwbinder
system_ota = https://github.com/supechicken/waydroid-androidtv-build/releases
vendor_ota = https://github.com/supechicken/waydroid-androidtv-build/releases

[properties]
ro.hardware.gralloc = gbm
ro.hardware.egl = mesa
ro.hardware.vulkan = radeonsi
```

**Critical GPU properties:**

- `ro.hardware.gralloc = gbm` -- uses AMD GPU for graphics buffer allocation
- `ro.hardware.egl = mesa` -- Mesa EGL for OpenGL ES
- `ro.hardware.vulkan = radeonsi` -- AMD Vulkan driver

### 6.3 Create Required Directories and Files

```bash
sudo mkdir -p /var/lib/waydroid/{lxc/waydroid,rootfs}
sudo touch /var/lib/waydroid/waydroid.prop
sudo touch /var/lib/waydroid/waydroid_base.prop
```

### 6.4 Configure Audio Mount

Add the audio device mount to `/var/lib/waydroid/lxc/waydroid/config_nodes`:

```
lxc.mount.entry = /dev/snd dev/snd none bind,create=dir,optional 0 0
```

This mounts the host's `/dev/snd` into the Android container so apps can output audio via HDMI.

---

## 7. Phase 5: Start Android TV

### 7.1 Enable and Start the Container

```bash
sudo systemctl enable waydroid-container
sudo systemctl start waydroid-container
```

### 7.2 Launch the UI

As root or via sudo, launch the Android TV UI under the `tv` user's Wayland session:

```bash
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 WAYLAND_DISPLAY=wayland-0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus waydroid show-full-ui' &
```

Wait ~60 seconds for Android TV to fully boot. You'll see a LineageOS boot animation, then the Android TV home screen.

### 7.3 Verify

```bash
waydroid status
```

Expected:

```
Session:    RUNNING
Container:  RUNNING
IP:         192.168.240.x
```

### 7.4 Disable Package Verification

Required to sideload APKs without errors:

```bash
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/settings put global verifier_verify_adb_installs 0
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/settings put global package_verifier_enable 0
```

---

## 8. Phase 6: App Installation

Since `waydroid app install` can fail due to a waydroidplatform service issue (see [Known Issues](#12-known-issues--limitations)), use direct installation via `lxc-attach`:

### 8.1 Download x86-Compatible APKs

```bash
# SmartTube (4K YouTube, no ads, remote control support)
wget -O /tmp/smarttube.apk "https://github.com/yuliskov/SmartTube/releases/download/30.68s/SmartTube_stable_30.68_x86.apk"

# Jellyfin Android TV
wget -O /tmp/jellyfin.apk "https://repo.jellyfin.org/files/client/androidtv/jellyfin-androidtv-v0.19.5-release.apk"
```

> **Important:** Always download **x86** or **x86_64** APKs. ARM-only APKs will fail with `INSTALL_FAILED_NO_MATCHING_ABIS`.

### 8.2 Copy APKs into the Android Container

```bash
cat /tmp/smarttube.apk | lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/sh -c 'cat > /data/local/tmp/smarttube.apk'

cat /tmp/jellyfin.apk | lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/sh -c 'cat > /data/local/tmp/jellyfin.apk'
```

### 8.3 Install

```bash
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/pm install -r /data/local/tmp/smarttube.apk
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/pm install -r /data/local/tmp/jellyfin.apk
```

### 8.4 Verify

```bash
waydroid shell pm list packages | grep -E "smarttube|jellyfin"
```

Expected:

```
package:org.smarttube.stable
package:org.jellyfin.androidtv
```

### 8.5 Installing Additional APKs

The general pattern for any x86-compatible APK:

```bash
# 1. Download
wget -O /tmp/app.apk "https://example.com/app-x86.apk"

# 2. Copy into container
cat /tmp/app.apk | lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/sh -c 'cat > /data/local/tmp/app.apk'

# 3. Install
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/pm install -r /data/local/tmp/app.apk
```

---

## 9. Phase 7: 4K & Audio Optimization

### 9.1 SmartTube Settings

The display runs at 3840x2160 @ 60Hz, but **SmartTube defaults to 1080p**. You must configure it manually:

#### Video Settings (Settings > Video)

| Setting | Value | Why |
|---------|-------|-----|
| Preferred codec | **VP9** | Best balance of quality/performance on AMD GPU |
| Preferred quality | **2160p60** or **Auto (High quality)** | Enables 4K output |
| Video buffer | **HIGH** | Critical for smooth 4K streaming |
| Buffer type | **Media Source** | Recommended for stability |

#### Player Settings (Settings > Player)

| Setting | Value | Why |
|---------|-------|-----|
| Audio tunneling | **ON** | Hardware audio passthrough, reduces CPU load |
| Frame drops | **ON** | Prevents stuttering by dropping frames when needed |
| Player engine | **ExoPlayer** | Recommended |
| Audio format | **AUTO** | Let the system choose |
| Audio delay | **0ms** | Adjust only if audio is out of sync |

#### General Settings (Settings > General)

| Setting | Value | Why |
|---------|-------|-----|
| Background playback | **OFF** | Saves resources |
| Picture in Picture | **OFF** | Not needed for TV use |

### 9.2 System-Level Media Optimizations

Add these properties to `/var/lib/waydroid/waydroid.prop`:

```properties
# Enable Codec2 HAL for hardware video decoding
debug.stagefright.ccodec=1

# Media optimizations
media.stagefright.enable-player=true
media.stagefright.use-awesome=true

# Hardware rendering
debug.sf.hw=1
debug.egl.hw=1
debug.composition.type=c2d
persist.sys.ui.hw=1
debug.hwui.renderer=skiagl

# Audio tunneling
tunnel.audio.encode=true

# PulseAudio path for audio routing
waydroid.pulse_runtime_path=/run/user/1001/pulse
```

**Restart Android TV after making changes:**

```bash
waydroid session stop
systemctl restart waydroid-container
sleep 5
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 WAYLAND_DISPLAY=wayland-0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus waydroid show-full-ui' &
```

Wait ~60 seconds for full boot.

### 9.3 Codec Priority

| Codec | Quality | AMD iGPU HW Support | CPU Load | Best For |
|-------|---------|---------------------|----------|----------|
| **VP9** | Excellent | Full HW decode (RDNA 2+) | Low | **4K 60fps (recommended)** |
| **AV1** | Best | Full HW decode (RDNA 3+), partial on older | Medium | Latest content, 8K |
| **AVC (H.264)** | Good | Full HW decode | Medium | 1080p, older devices |

For 4K @ 60fps on AMD Radeon iGPUs: **use VP9**. Check `vainfo` output on your system to confirm which codecs have hardware decode support.

### 9.4 Network Requirements

4K streaming requires:
- **Minimum**: 25 Mbps
- **Recommended**: 50+ Mbps for VP9 4K60
- Ethernet is preferred over WiFi

---

## 10. Phase 8: Display & UI Polish

### 10.1 Fullscreen Methods

| Method | How |
|--------|-----|
| Keyboard | Press **F11** while the Waydroid window is focused |
| Maximize | Press **Super + Up Arrow** or **Alt + F10** |
| Double-click | Double-click the title bar |
| Command line | `su - tv -c 'DISPLAY=:0 wmctrl -r "Waydroid" -b add,fullscreen'` |

### 10.2 Auto-Start Android TV on Boot

Create `/home/tv/.config/autostart/waydroid.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Android TV
Exec=/home/tv/.local/bin/start-android-tv.sh
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Comment=Start Android TV fullscreen on login
```

```bash
chown tv:tv /home/tv/.config/autostart/waydroid.desktop
```

### 10.3 GNOME Tweaks for TV Experience

**Disable screen blanking** (prevent screen turning off during videos):

```bash
gsettings set org.gnome.desktop.session idle-delay 0
```

**Increase font size** (for couch viewing):

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5
```

**Hide GNOME top bar:**

```bash
apt install gnome-shell-extension-manager
# Then install the "Hide Top Bar" extension
```

### 10.4 Boot Sequence

When everything is configured:

1. System powers on -> Proxmox starts VM (if `onboot: 1`)
2. Ubuntu boots -> GDM starts
3. User `tv` auto-logs in to GNOME/Wayland
4. `waydroid-container` service starts automatically
5. Autostart desktop entry launches Android TV UI
6. Android TV home screen appears -- grab your remote

---

## 11. Phase 9 (Optional): Bluetooth Setup

This section covers Bluetooth audio for wireless headphones/speakers. Android TV in Waydroid cannot directly access Bluetooth hardware (different Bluetooth stacks), so the approach is: passthrough the USB controller, pair devices from Linux, and route audio through PipeWire.

### 11.1 Identify Bluetooth Hardware

On the Proxmox host:

```bash
# Find Bluetooth USB device
lsusb | grep -i bluetooth

# Find which PCI USB controller handles it
for i in /sys/bus/usb/devices/usb*; do
  bus=$(basename $i | sed 's/usb//')
  pci=$(readlink $i | grep -oP '\d+:\d+:\d+\.\d+' | tail -1)
  echo "Bus $bus -> PCI $pci"
done
```

### 11.2 Passthrough USB Controller

Pass the entire USB controller (recommended over individual USB device passthrough for better firmware compatibility):

```bash
# On Proxmox host (replace 103 with your VM ID, and the PCI address with your USB controller's address)
qm set <VMID> -hostpci2 0000:c7:00.0,pcie=1
```

Restart the VM:

```bash
qm stop <VMID> && sleep 5 && qm start <VMID>
```

### 11.3 Install Bluetooth Packages in VM

```bash
apt install -y bluez blueman rfkill
```

### 11.4 Verify Bluetooth

```bash
lsusb | grep -i bluetooth
hciconfig -a
rfkill list bluetooth
```

Expected: `hci0` showing `UP RUNNING`.

If you see firmware errors (`FW download error`), the firmware may need decompression:

```bash
# Example for Intel AX210
zstd -d -k /lib/firmware/intel/ibt-0041-0041.sfi.zst -o /lib/firmware/intel/ibt-0041-0041.sfi
zstd -d -k /lib/firmware/intel/ibt-0040-0041.ddc.zst -o /lib/firmware/intel/ibt-0041-0041.ddc
modprobe -r btusb && modprobe btusb
```

### 11.5 Blueman GUI

```bash
systemctl enable blueman-mechanism
```

Create `/usr/local/bin/bluetooth-gui`:

```bash
#!/bin/bash
export DISPLAY=:0
export WAYLAND_DISPLAY=wayland-0
export XDG_RUNTIME_DIR=/run/user/1001

if pgrep -x "blueman-manager" > /dev/null; then
    pkill blueman-manager
else
    su - tv -c "WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1001 blueman-manager" &
fi
```

```bash
chmod +x /usr/local/bin/bluetooth-gui
```

### 11.6 Bluetooth HTTP API (Optional)

This sets up a lightweight HTTP REST API server on the VM that exposes Bluetooth control as simple GET endpoints. These are standard HTTP endpoints -- you can call them from **anything**: Home Assistant, Postman, `curl`, a custom mobile app, a browser, or any HTTP client on your network.

Create `/usr/local/bin/bluetooth-api`:

```python
#!/usr/bin/env python3
from http.server import HTTPServer, BaseHTTPRequestHandler
import subprocess
import json

class BluetoothHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        response = {"status": "ok"}

        if self.path == "/bluetooth/open":
            subprocess.Popen([
                "su", "-", "tv", "-c",
                "WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1001 blueman-manager"
            ])
            response["message"] = "Bluetooth GUI opened"

        elif self.path == "/bluetooth/close":
            subprocess.run(["pkill", "blueman-manager"])
            response["message"] = "Bluetooth GUI closed"

        elif self.path == "/bluetooth/toggle":
            result = subprocess.run(["pgrep", "-x", "blueman-manager"], capture_output=True)
            if result.returncode == 0:
                subprocess.run(["pkill", "blueman-manager"])
                response["message"] = "Bluetooth GUI closed"
            else:
                subprocess.Popen([
                    "su", "-", "tv", "-c",
                    "WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1001 blueman-manager"
                ])
                response["message"] = "Bluetooth GUI opened"

        elif self.path == "/bluetooth/scan":
            subprocess.run(["bluetoothctl", "scan", "on"], timeout=2, capture_output=True)
            import time
            time.sleep(5)
            result = subprocess.run(["bluetoothctl", "devices"], capture_output=True, text=True)
            devices = []
            for line in result.stdout.strip().split("\n"):
                if line.startswith("Device "):
                    parts = line.split(" ", 2)
                    if len(parts) >= 3:
                        devices.append({"mac": parts[1], "name": parts[2]})
            response["devices"] = devices

        elif self.path == "/bluetooth/status":
            result = subprocess.run(["hciconfig", "hci0"], capture_output=True, text=True)
            response["hci"] = result.stdout

        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Access-Control-Allow-Origin", "*")
        self.end_headers()
        self.wfile.write(json.dumps(response, indent=2).encode())

if __name__ == "__main__":
    server = HTTPServer(("0.0.0.0", 8888), BluetoothHandler)
    print("Bluetooth API running on http://0.0.0.0:8888")
    server.serve_forever()
```

```bash
chmod +x /usr/local/bin/bluetooth-api
```

Create the systemd service at `/etc/systemd/system/bluetooth-api.service`:

```ini
[Unit]
Description=Bluetooth Control API for Home Assistant
After=network.target bluetooth.service

[Service]
Type=simple
ExecStart=/usr/local/bin/bluetooth-api
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable bluetooth-api
systemctl start bluetooth-api
```

**API endpoints:**

All endpoints are simple HTTP GET requests that return JSON responses. Replace `<VM-IP>` with your VM's IP address.

| Endpoint | Action | Response |
|----------|--------|----------|
| `GET http://<VM-IP>:8888/bluetooth/open` | Open Bluetooth GUI on TV | `{"status": "ok", "message": "Bluetooth GUI opened"}` |
| `GET http://<VM-IP>:8888/bluetooth/close` | Close Bluetooth GUI | `{"status": "ok", "message": "Bluetooth GUI closed"}` |
| `GET http://<VM-IP>:8888/bluetooth/toggle` | Toggle Bluetooth GUI | `{"status": "ok", "message": "..."}` |
| `GET http://<VM-IP>:8888/bluetooth/scan` | Scan and return nearby devices | `{"status": "ok", "devices": [...]}` |
| `GET http://<VM-IP>:8888/bluetooth/status` | Get adapter status | `{"status": "ok", "hci": "..."}` |

**Example usage from any HTTP client:**

```bash
# curl
curl http://192.168.1.159:8888/bluetooth/toggle

# Or open in any browser:
# http://192.168.1.159:8888/bluetooth/scan
```

You can integrate these endpoints with Postman, a custom mobile app, Home Assistant, Node-RED, or any tool that can make HTTP requests.

**Home Assistant example (`configuration.yaml`):**

```yaml
rest_command:
  bluetooth_open:
    url: "http://<VM-IP>:8888/bluetooth/open"
    method: GET
  bluetooth_toggle:
    url: "http://<VM-IP>:8888/bluetooth/toggle"
    method: GET

script:
  open_tv_bluetooth:
    alias: "Open TV Bluetooth"
    sequence:
      - service: rest_command.bluetooth_toggle
```

### 11.7 Audio Flow

```
Android TV App -> Waydroid -> PipeWire -> Bluetooth Headphones
```

Bluetooth devices are paired from Linux. Since Android uses Linux's audio system (PipeWire), audio from Android TV apps automatically plays through paired Bluetooth devices.

To set Bluetooth headphones as the default output:

```bash
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 pactl set-default-sink <BLUETOOTH_SINK_NAME>'
```

### 11.8 Disable Bluetooth Notifications

> **Known issue:** Despite applying these settings, Bluetooth connection notifications may still appear. See [Known Issues](#12-known-issues--limitations).

```bash
mkdir -p /etc/dconf/db/local.d
cat > /etc/dconf/db/local.d/00-disable-notifications << 'EOF'
[org/gnome/desktop/notifications]
show-banners=false
show-in-lock-screen=false

[org/blueman/general]
notification-daemon=false

[org/blueman/plugins/ConnectionNotifier]
enabled=false

[org/blueman/plugins/StatusNotifierItem]
enabled=false
EOF

mkdir -p /etc/dconf/db/local.d/locks
cat > /etc/dconf/db/local.d/locks/00-disable-notifications << 'EOF'
/org/gnome/desktop/notifications/show-banners
/org/gnome/desktop/notifications/show-in-lock-screen
/org/blueman/general/notification-daemon
/org/blueman/plugins/ConnectionNotifier/enabled
/org/blueman/plugins/StatusNotifierItem/enabled
EOF

dconf update
systemctl restart gdm
```

---

## 12. Known Issues & Limitations

### Unsolved Issues

| Issue | Status | Details |
|-------|--------|---------|
| **4K playback is laggy** | Unsolved | Despite all optimizations (C2 codec, VP9, buffer settings, waydroid.prop tweaks), 4K video still stutters/lags. 1080p and 1440p work fine. All attempted fixes are documented in [Phase 7](#9-phase-7-4k--audio-optimization). |
| **HDR not working** | Unsolved | HDR content does not display correctly. |
| **Bluetooth notifications still appear** | Unsolved | Despite dconf settings to disable notifications, Bluetooth connection/disconnection notifications still show up on screen. |

### Known Limitations

| Limitation | Workaround |
|------------|------------|
| **Play Store infinite loading** | Waydroid devices aren't Google-certified. Bypass Play Store entirely by sideloading APKs via `pm install`. |
| **Widevine L3 only** | Netflix, Prime Video, and other DRM-protected services are limited to 720p. This is a fundamental Widevine limitation in Waydroid (L3 = software-only DRM). |
| **x86_64 APKs only** | ARM apps will fail with `INSTALL_FAILED_NO_MATCHING_ABIS`. Always download x86/x86_64 variants. |
| **AIDL3 binder protocol mismatch** | Waydroid auto-detects and adds `binder_protocol = aidl3` and `service_manager_protocol = aidl3` to `waydroid.cfg` on every boot. These cause `waydroidplatform` service crashes, but Android still boots and apps work. Install apps via `lxc-attach` + `pm install` instead of `waydroid app install`. This is non-critical. |
| **Windowed mode** | Android TV runs in a window by default, not true fullscreen kiosk mode. Use F11 or the autostart script to maximize. |

---

## 13. Troubleshooting

### Android TV Won't Boot

```bash
# Check container status
systemctl status waydroid-container

# Restart the container
systemctl restart waydroid-container

# Check Waydroid status
waydroid status

# Check if Android finished booting
waydroid shell getprop sys.boot_completed
# Should return: 1
```

### Android Data Corrupted / Stuck in Boot Loop

```bash
# Nuclear option: clear all Android data and restart fresh
waydroid session stop
rm -rf /var/lib/waydroid/data
rm -rf /home/tv/.local/share/waydroid
systemctl restart waydroid-container
sleep 5
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 WAYLAND_DISPLAY=wayland-0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus waydroid show-full-ui'
```

> **Warning:** This deletes all Android data including installed apps. You'll need to reinstall APKs.

### GPU Not Working

```bash
# Check driver is loaded
lsmod | grep amdgpu

# Check for driver errors
dmesg | grep amdgpu

# Verify device nodes
ls -la /dev/dri/

# Verify firmware is present
ls /lib/firmware/amdgpu/

# Reload driver
modprobe -r amdgpu && modprobe amdgpu
```

### No Display / Black Screen

```bash
# Verify GPU renderer
glxinfo | grep "OpenGL renderer"

# Check Waydroid logs
tail -f /var/lib/waydroid/waydroid.log

# Verify Wayland session is active
echo $XDG_SESSION_TYPE  # Should show: wayland
loginctl list-sessions
```

### No Audio

```bash
# Check if audio devices are visible to Android
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/ls -la /dev/snd/

# Should show controlC0, controlC1, pcmC1D3p, etc.

# Check Linux audio
aplay -l
speaker-test -t wav -c 2

# Verify PipeWire is running
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 pactl info'
```

### App Installation Fails

**"INSTALL_FAILED_VERIFICATION_FAILURE":**

```bash
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/settings put global verifier_verify_adb_installs 0
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/settings put global package_verifier_enable 0
```

**"INSTALL_FAILED_NO_MATCHING_ABIS":**

You're trying to install an ARM APK. Download the x86/x86_64 version instead.

### SmartTube Shows No Codec Options (VP9/AV1 Missing)

You're running the standard Android build instead of the Android TV build. Verify:

```bash
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/getprop ro.build.flavor
```

Should show: `lineage_waydroid_x86_64-userdebug`

If not, follow [Phase 4](#6-phase-4-android-tv-image-setup) to install the SupeChicken ATV build.

### Video Quality Stuck at 1080p

1. SmartTube Settings > Video > Preferred quality > **2160p60** or **Maximum**
2. Some videos aren't available in 4K -- try a known 4K video (search "Costa Rica 4K 60fps")
3. Check internet speed (need 25+ Mbps for 4K)

### Wayland Session Issues

```bash
# Verify Wayland is running
echo $WAYLAND_DISPLAY

# Check user sessions
loginctl list-sessions
loginctl show-session <session-id>
```

### Bluetooth Not Found

```bash
# Check USB controller passthrough
lspci | grep -i usb

# Check Bluetooth USB is visible
lsusb | grep -i bluetooth

# Check for errors
dmesg | grep -i bluetooth
```

If firmware errors appear, pass the entire USB controller instead of individual USB devices (see [Phase 9](#11-phase-9-optional-bluetooth-setup)).

---

## 14. Quick Reference

### Start / Stop

```bash
# Start Android TV UI
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 WAYLAND_DISPLAY=wayland-0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus waydroid show-full-ui'

# Stop Android session
waydroid session stop

# Restart the container
systemctl restart waydroid-container

# Full restart sequence
waydroid session stop
systemctl restart waydroid-container
sleep 5
su - tv -c 'XDG_RUNTIME_DIR=/run/user/1001 WAYLAND_DISPLAY=wayland-0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus waydroid show-full-ui' &
```

### Launch Apps

```bash
# SmartTube
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/am start -n org.smarttube.stable/com.liskovsoft.smartyoutubetv2.tv.ui.main.SplashActivity

# Jellyfin
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/am start -n org.jellyfin.androidtv/.ui.startup.StartupActivity
```

### Install APKs

```bash
# Copy APK into container
cat /path/to/app.apk | lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/sh -c 'cat > /data/local/tmp/app.apk'

# Install
lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- /system/bin/pm install -r /data/local/tmp/app.apk

# List installed packages
waydroid shell pm list packages
```

### Diagnostics

```bash
# Waydroid status
waydroid status

# GPU check
vainfo
ls -la /dev/dri/

# GPU temperature and load
cat /sys/class/drm/card0/device/gpu_busy_percent
cat /sys/kernel/debug/dri/0/amdgpu_pm_info

# Android logs
timeout 10 waydroid logcat

# Container service logs
journalctl -u waydroid-container -f

# CPU usage during playback
top

# Check if Android finished booting
waydroid shell getprop sys.boot_completed
```

### Bluetooth

```bash
# Open Bluetooth GUI on TV
/usr/local/bin/bluetooth-gui

# Scan for devices
bluetoothctl scan on

# Pair
bluetoothctl pair AA:BB:CC:DD:EE:FF

# Check status
hciconfig -a
```

---

## 15. File Locations & Configuration Reference

### Configuration Files

| File | Purpose |
|------|---------|
| `/var/lib/waydroid/waydroid.cfg` | Main Waydroid config (GPU properties, image paths, binder settings) |
| `/var/lib/waydroid/waydroid.prop` | Android system properties (media optimizations, codec settings) |
| `/var/lib/waydroid/waydroid_base.prop` | Base Android properties |
| `/var/lib/waydroid/lxc/waydroid/config_nodes` | LXC device mounts (audio: `/dev/snd`) |
| `/etc/gdm3/custom.conf` | GDM auto-login and Wayland settings |
| `/etc/modules` | Kernel modules loaded at boot (`amdgpu`) |
| `/home/tv/.config/autostart/waydroid.desktop` | Auto-start Android TV on login |
| `/etc/pve/qemu-server/<VMID>.conf` | Proxmox VM config (on host, e.g., `103.conf`) |
| `/etc/default/grub` | Kernel parameters (on host: `amd_iommu=on iommu=pt`) |

### Data Directories

| Directory | Purpose |
|-----------|---------|
| `/var/lib/waydroid/images/` | Android system and vendor images |
| `/var/lib/waydroid/data/` | Android user data |
| `/var/lib/waydroid/lxc/waydroid/` | LXC container runtime |
| `/var/lib/waydroid/rootfs/` | Waydroid rootfs mount |
| `/home/tv/.local/share/waydroid/` | Per-user Waydroid data |

### Logs

| Log | How to View |
|-----|-------------|
| Waydroid log | `/var/lib/waydroid/waydroid.log` |
| Container service | `journalctl -u waydroid-container` |
| Android logcat | `waydroid logcat` or `timeout 10 waydroid logcat` |
| GPU driver | `dmesg \| grep amdgpu` |

### User Account

| Field | Value |
|-------|-------|
| Username | `tv` |
| Password | `tv` |
| UID | 1001 |
| Groups | video, render, audio, sudo |
| Auto-login | Enabled via GDM |

---

## 16. Credits & Links

### Key References

- **AMD iGPU Passthrough / VBIOS Extraction**: [isc30/ryzen-gpu-passthrough-proxmox](https://github.com/isc30/ryzen-gpu-passthrough-proxmox) -- used to create the `vbios_7xxx.bin` ROM file
- **Android TV Build**: [supechicken/waydroid-androidtv-builds](https://github.com/supechicken/waydroid-androidtv-builds) -- SupeChicken's WayDroid Android TV builds (LineageOS 20 ATV x86_64)
- **SmartTube**: [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube) -- ad-free YouTube client with 4K, SponsorBlock, and remote control support
- **Waydroid Documentation**: [docs.waydro.id](https://docs.waydro.id/)

### Additional Resources

- Proxmox PCI Passthrough: https://pve.proxmox.com/wiki/PCI_Passthrough
- AMD GPU (Arch Wiki): https://wiki.archlinux.org/title/AMDGPU
- VFIO Documentation: https://www.kernel.org/doc/html/latest/driver-api/vfio.html
- XDA Forums - Android TV for Waydroid: https://xdaforums.com/t/android-tv-for-waydroid-x86-64-arm64.4754432/

### Build Information (Example System)

| Field | Value |
|-------|-------|
| Guest OS | Ubuntu 25.04 (Plucky Puffin) |
| Kernel | 6.14.0-36-generic |
| GPU (example) | AMD Radeon 890M (iGPU passthrough) |
| Waydroid | 1.6.0 |
| Android TV | LineageOS 20 (Android 13), SupeChicken ATV build (2025-09-13) |
