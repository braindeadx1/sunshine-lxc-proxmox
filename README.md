# Sunshine Game Streaming in Proxmox LXC Container (GPU Sharing, No Passthrough)

A complete guide to running [Sunshine](https://github.com/LizardByte/Sunshine) (Moonlight-compatible game streaming) inside a **privileged Proxmox LXC container** with shared NVIDIA GPUs — no PCIe passthrough or IOMMU required.

## Why This Guide Exists

Most Sunshine/Moonlight guides assume a VM with GPU passthrough or a bare-metal setup. Running Sunshine in an LXC container is significantly more challenging due to:

- **No GPU passthrough** — GPU is shared between host and container via device node bind mounts
- **No udevd** — `/sys` is read-only in LXC, so `systemd-udevd` won't start by default
- **Mouse stuck in center** — Sunshine v2025+ uses `inputtino` for input, which creates virtual devices via `/dev/uinput`. Without udevd, Xorg never detects these devices, making mouse/keyboard input impossible

This guide solves all of these issues.

## Tested Environment

| Component | Version |
|-----------|---------|
| Proxmox VE | 8.4.17 (Kernel 6.11.11-2-pve) |
| Container OS | Debian 12 (Bookworm) |
| Sunshine | v2025.122.141614 (LizardByte) |
| NVIDIA Driver | 580.82.07 |
| GPUs | RTX 3090 + RTX 4070 Ti (shared) |
| Desktop | XFCE4 |
| Display Server | Xorg with dummy driver |

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│ Proxmox Host (PVE)                              │
│  NVIDIA Driver 580.82.07                        │
│  /dev/nvidia0, /dev/nvidia1, /dev/uinput        │
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │ LXC Container (privileged)              │    │
│  │  NVIDIA Driver 580.82.07 (userspace)    │    │
│  │  udevd (manually started)               │    │
│  │  Xorg :10 (dummy driver)                │    │
│  │  XFCE4 Desktop                          │    │
│  │  Sunshine → Moonlight streaming         │    │
│  │                                         │    │
│  │  Ports: 47984, 47989, 47990, 48010      │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

---

## Step 1: Create the LXC Container

Create a **privileged** Debian 12 container in Proxmox. Recommended specs:

- **CPU:** 4+ cores
- **RAM:** 8 GB+
- **Disk:** 64 GB+
- **Network:** Bridge (DHCP or static IP)

> **Important:** The container **must** be privileged. Unprivileged containers cannot access GPU devices or `/dev/uinput` reliably.

---

## Step 2: Configure GPU Sharing (Container Config)

Edit the container config on the Proxmox host:

```bash
nano /etc/pve/lxc/<CTID>.conf
```

Add the following lines (adjust device numbers if your GPU setup differs):

```ini
# Enable nesting
features: nesting=1

# Allow access to NVIDIA devices and input devices
lxc.cgroup2.devices.allow: c 195:* rwm
lxc.cgroup2.devices.allow: c 508:* rwm
lxc.cgroup2.devices.allow: c 511:* rwm
lxc.cgroup2.devices.allow: c 10:223 rwm
lxc.cgroup2.devices.allow: c 13:* rwm

# Bind mount NVIDIA devices
lxc.mount.entry: /dev/nvidia0 dev/nvidia0 none bind,optional,create=file
lxc.mount.entry: /dev/nvidia1 dev/nvidia1 none bind,optional,create=file
lxc.mount.entry: /dev/nvidiactl dev/nvidiactl none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm dev/nvidia-uvm none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm-tools dev/nvidia-uvm-tools none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-caps/nvidia-cap1 dev/nvidia-caps/nvidia-cap1 none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-caps/nvidia-cap2 dev/nvidia-caps/nvidia-cap2 none bind,optional,create=file

# Bind mount input devices (required for Sunshine input)
lxc.mount.entry: /dev/uinput dev/uinput none bind,optional,create=file
lxc.mount.entry: /dev/input dev/input none bind,optional,create=dir
```

### cgroup2 Device Numbers Reference

| Major | Device | Purpose |
|-------|--------|---------|
| 195 | nvidia* | NVIDIA GPU devices |
| 508 | nvidia-uvm | NVIDIA Unified Virtual Memory |
| 511 | nvidia-caps | NVIDIA capabilities |
| 10:223 | uinput | User-space input device creation |
| 13 | input/* | Input event devices |

> **Note:** Major numbers for nvidia-uvm (508) and nvidia-caps (511) may differ on your system. Check with `ls -la /dev/nvidia*` on the host.

---

## Step 3: Install NVIDIA Drivers in Container

The driver version inside the container **must exactly match** the host driver version.

```bash
# Check host driver version
nvidia-smi --query-gpu=driver_version --format=csv,noheader
# Example output: 580.82.07
```

Inside the container:

```bash
# Download the EXACT same driver version
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/580.82.07/NVIDIA-Linux-x86_64-580.82.07.run

# Install userspace-only (no kernel modules — the host provides those)
chmod +x NVIDIA-Linux-x86_64-580.82.07.run
./NVIDIA-Linux-x86_64-580.82.07.run --no-kernel-modules

# Verify
nvidia-smi
```

---

## Step 4: Install Desktop Environment and Dependencies

```bash
apt update && apt install -y \
    xfce4 xfce4-terminal \
    xserver-xorg-video-dummy \
    xserver-xorg-input-all \
    xserver-xorg-input-libinput \
    dbus-x11 \
    xinput \
    pulseaudio
```

---

## Step 5: Install Sunshine

Download the latest `.deb` from [LizardByte Releases](https://github.com/LizardByte/Sunshine/releases):

```bash
wget https://github.com/LizardByte/Sunshine/releases/latest/download/sunshine-debian-bookworm-amd64.deb
apt install -y ./sunshine-debian-bookworm-amd64.deb
```

---

## Step 6: Create a Dedicated User

```bash
useradd -m -s /bin/bash -G audio,video,render,input steam
echo "steam:steam" | chpasswd
```

> **Important:** The user **must** be in the `input` group to access `/dev/input/*` and `/dev/uinput`.

Enable lingering so user services persist without an active login session:

```bash
loginctl enable-linger steam
```

---

## Step 7: Configure Xorg (Dummy Driver)

Create `/etc/X11/xorg-dummy.conf`:

```ini
Section "Device"
    Identifier "dummy"
    Driver "dummy"
    VideoRam 256000
EndSection

Section "Screen"
    Identifier "screen"
    Device "dummy"
    DefaultDepth 24
    SubSection "Display"
        Depth 24
        Modes "1920x1080"
    EndSubSection
EndSection

Section "ServerLayout"
    Identifier "layout"
    Screen "screen"
    Option "AutoAddDevices" "true"
    Option "AutoAddGPU" "false"
EndSection

Section "ServerFlags"
    Option "DontVTSwitch" "true"
    Option "AllowMouseOpenFail" "true"
    Option "AutoAddDevices" "true"
EndSection
```

### Why Xorg Dummy and NOT Xvfb?

- **Xvfb** does not support `libinput` or udev device hotplugging — Sunshine's virtual mouse/keyboard devices are completely invisible to Xvfb
- **Xorg with dummy driver** supports `AutoAddDevices` via udev, allowing Sunshine's `inputtino`-created virtual devices to be detected

---

## Step 8: Configure Sunshine

Set up credentials for the web UI:

```bash
su - steam -c "sunshine --creds steam steam"
```

Create `~steam/.config/sunshine/sunshine.conf`:

```ini
origin_web_ui_allowed = wan
address_family = both
upnp = disabled
```

| Setting | Purpose |
|---------|---------|
| `origin_web_ui_allowed = wan` | Allow web UI access from any network (needed for remote pairing) |
| `address_family = both` | Listen on IPv4 and IPv6 |
| `upnp = disabled` | Disable UPnP (not needed in local network) |

---

## Step 9: Create the Startup Script

This is the **critical part** that solves the mouse/keyboard input issue in LXC containers.

Create `/usr/local/bin/start-gaming.sh`:

```bash
#!/bin/bash

# === CRITICAL: Fix for LXC containers ===
# Remount /sys read-write (needed for udevd)
# In LXC, /sys is mounted read-only by default, which prevents
# udevd from starting. Without udevd, Xorg cannot detect
# Sunshine's virtual input devices (mouse/keyboard via uinput).
mount -o remount,rw /sys

# Start udevd manually
# systemd won't auto-start it because the ConditionPathIsReadWrite=/sys
# check fails before we remount. Starting it directly bypasses this.
/lib/systemd/systemd-udevd --daemon
sleep 1

# Trigger udev to process existing input devices
udevadm trigger --subsystem-match=input
udevadm settle

# Start Xorg with dummy driver on display :10
Xorg :10 -config /etc/X11/xorg-dummy.conf -noreset -novtswitch &
sleep 2

# Start XFCE desktop as the steam user
su - steam -c "export DISPLAY=:10 && export XDG_RUNTIME_DIR=/run/user/1000 && startxfce4 &"
sleep 3

# Start Sunshine as the steam user
su - steam -c "export DISPLAY=:10 && export XDG_RUNTIME_DIR=/run/user/1000 && nohup sunshine > /tmp/sunshine.log 2>&1 &"
```

```bash
chmod +x /usr/local/bin/start-gaming.sh
```

---

## Step 10: Create Systemd Service for Autostart

Create `/etc/systemd/system/gaming-stack.service`:

```ini
[Unit]
Description=Gaming Stack (Xorg + XFCE + Sunshine)
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/bin/start-gaming.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Enable it:

```bash
systemctl daemon-reload
systemctl enable gaming-stack.service
```

---

## Step 11: Reboot and Verify

```bash
# Reboot the container
reboot

# After boot, verify everything is running:
ps aux | grep -E "udevd|Xorg|xfce4-session|sunshine" | grep -v grep

# Expected output:
# root  ... /lib/systemd/systemd-udevd --daemon
# root  ... /usr/lib/xorg/Xorg :10 -config /etc/X11/xorg-dummy.conf -noreset -novtswitch
# steam ... xfce4-session
# steam ... sunshine

# Verify Sunshine ports
ss -tlnp | grep sunshine
# Expected: 47984, 47989, 47990, 48010 on *:*

# Verify input devices are registered in Xorg
su - steam -c "DISPLAY=:10 xinput list"
# Expected (after Moonlight connects):
# ⎡ Virtual core pointer
# ⎜   ↳ Virtual core XTEST pointer
# ⎜   ↳ Wolf mouse (abs) virtual device    ← Sunshine absolute mouse
# ⎜   ↳ Mouse passthrough                  ← Sunshine relative mouse
# ⎣ Virtual core keyboard
#     ↳ Virtual core XTEST keyboard
#     ↳ Keyboard passthrough                ← Sunshine keyboard
```

---

## Step 12: Connect with Moonlight

1. Install [Moonlight](https://moonlight-stream.org/) on your client device
2. Open Moonlight — your host should appear automatically via Avahi/mDNS
3. If not found, add the container's IP manually (e.g., `192.168.1.62`)
4. Open the Sunshine web UI at `https://<container-ip>:47990` and enter the PIN shown in Moonlight
5. Start streaming!

### Sunshine Web UI

Access at `https://<container-ip>:47990`
- Default credentials: whatever you set in Step 8
- Add applications (Steam, Desktop, etc.)
- Configure resolution, bitrate, encoder settings

---

## Troubleshooting

### Mouse stuck in center / No mouse movement

This is the #1 issue with Sunshine in LXC containers.

**Cause:** Sunshine v2025+ uses `inputtino` to create virtual input devices via `/dev/uinput`. Without `udevd` running, Xorg never detects these devices.

**Verify:**
```bash
# Check if udevd is running
ps aux | grep udevd

# Check if /sys is read-write
mount | grep "sysfs on /sys"
# Must show (rw,...) NOT (ro,...)

# Check if Sunshine's input devices exist
cat /proc/bus/input/devices | grep -A 3 "Mouse passthrough"
cat /proc/bus/input/devices | grep -A 3 "Keyboard passthrough"

# Check if Xorg sees the devices
su - steam -c "DISPLAY=:10 xinput list"
# Must show "Wolf mouse" and "Keyboard passthrough"
```

**Fix:** Ensure the startup script includes:
```bash
mount -o remount,rw /sys
/lib/systemd/systemd-udevd --daemon
udevadm trigger --subsystem-match=input
udevadm settle
```

### Sunshine starts but Moonlight can't connect

**Check ports:**
```bash
ss -tlnp | grep sunshine
# All ports should listen on *:* (not 127.0.0.1)
```

**Check config:** Ensure `address_family = both` and `origin_web_ui_allowed = wan` in `sunshine.conf`.

### NVIDIA driver mismatch

```bash
# Host
cat /proc/driver/nvidia/version

# Container
nvidia-smi --query-gpu=driver_version --format=csv,noheader
```

Both versions **must be identical**. If the host driver is updated, reinstall the same version in the container.

### "Xvfb was working, why switch to Xorg dummy?"

Xvfb is a pure virtual framebuffer with **no input device support**. It ignores all `/dev/input/*` devices. When Sunshine creates virtual mouse/keyboard devices via uinput, Xvfb simply doesn't see them. Xorg with the dummy video driver provides a proper X server that supports libinput and udev device hotplugging.

### Encoder errors in Sunshine log

```
Error: cuda::cuda_t doesn't support any format other than AV_PIX_FMT_NV12
```

These are **harmless**. Sunshine tests various encoder configurations at startup and logs failures for unsupported formats. The log will explicitly state: `// Ignore any errors mentioned above, they are not relevant. //`

Working encoders will be listed:
```
Found H.264 encoder: h264_nvenc [nvenc]
Found HEVC encoder: hevc_nvenc [nvenc]
Found AV1 encoder: av1_nvenc [nvenc]
```

---

## Key Insights

1. **GPU sharing works without passthrough** — Multiple applications (Sunshine, Ollama, etc.) can share the GPU simultaneously via device node bind mounts
2. **udevd is the critical missing piece** — LXC containers mount `/sys` read-only, preventing udevd from auto-starting. Remounting `/sys` as read-write and manually starting udevd solves all input issues
3. **Xvfb is NOT suitable for Sunshine** — Use Xorg with the dummy video driver instead
4. **Privileged container is required** — Unprivileged containers cannot reliably access GPU and input devices
5. **Driver versions must match exactly** — Install the NVIDIA driver in the container with `--no-kernel-modules` using the exact same version as the host

---

## Ports Reference

| Port | Protocol | Purpose |
|------|----------|---------|
| 47984 | TCP/UDP | Control |
| 47989 | TCP | RTSP |
| 47990 | TCP | Web UI (HTTPS) |
| 48010 | TCP/UDP | Video Stream |

---

## License

This guide is provided as-is. Tested on the environment listed above. Your mileage may vary with different hardware, driver versions, or Proxmox releases.
