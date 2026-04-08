# ddplayer DAC Driver — Build & Install Instructions for Claude Agents

You are setting up, building, and installing the ddplayer DAC kernel module on a Raspberry Pi
running a modern kernel (6.x). Follow every step in order. Do not skip steps. Verify each step
before proceeding to the next.

## Files in this directory

| File               | Purpose                                              |
|--------------------|------------------------------------------------------|
| `ddplayer_dac.c`   | ASoC machine driver (kernel 6.x API)                 |
| `ddplayer-dac.dts` | Device tree overlay source                           |
| `Makefile`         | Kbuild makefile (out-of-tree module + dtbo)           |
| `setup.sh`         | Automated setup script (alternative to manual steps) |

---

## Step 0 — Confirm we are on a Raspberry Pi

```bash
cat /proc/device-tree/model
uname -r        # e.g. 6.6.51+rpt-rpi-v8
uname -m        # aarch64 (64-bit) or armv7l (32-bit)
cat /etc/os-release   # should show Raspberry Pi OS (Bookworm or later)
```

Record the kernel version (`KVER`) and architecture (`ARCH`) — you will need them below.

- If `uname -m` is `aarch64`, set `ARCH=arm64` throughout.
- If `uname -m` is `armv7l`, set `ARCH=arm` throughout.

---

## Step 1 — Install build prerequisites

```bash
sudo apt update
sudo apt install -y build-essential bc bison flex libssl-dev device-tree-compiler
```

---

## Step 2 — Obtain kernel build environment

You need a kernel build directory that matches the running kernel. There are two approaches.
**Try Option A first. Only fall back to Option B if A fails.**

### Option A — Install kernel headers package (preferred, fastest)

```bash
sudo apt install -y raspberrypi-kernel-headers
```

Verify the headers match the running kernel:

```bash
ls -d /lib/modules/$(uname -r)/build
```

If this directory exists and is not empty, **headers are ready**. Set:

```bash
KDIR=/lib/modules/$(uname -r)/build
```

Skip to Step 3.

**If the directory is missing or the package version doesn't match `uname -r`:**
The headers package may lag behind an upgraded kernel. Either reboot into the matching kernel
(`sudo reboot`), or proceed to Option B.

### Option B — Clone RPi kernel source from git

Use this when headers are unavailable or you need the full source tree.

1. Determine the correct branch. The branch name is `rpi-<major>.<minor>.y`. Extract from the
   running kernel version:

   ```bash
   # Example: uname -r = 6.6.51+rpt-rpi-v8 → branch = rpi-6.6.y
   KBRANCH="rpi-$(uname -r | grep -oP '^\d+\.\d+').y"
   echo "Using branch: $KBRANCH"
   ```

2. Clone (shallow, saves disk space and time):

   ```bash
   cd ~
   git clone --depth=1 --branch "$KBRANCH" https://github.com/raspberrypi/linux.git rpi-linux
   ```

   **This will take several minutes and ~1.5 GB of disk space.**

3. Configure with the running kernel's config:

   ```bash
   cd ~/rpi-linux
   modprobe configs 2>/dev/null   # ensure /proc/config.gz is available
   zcat /proc/config.gz > .config
   ```

   If `/proc/config.gz` does not exist:

   ```bash
   # Try the boot partition
   cp /boot/firmware/config-$(uname -r) .config 2>/dev/null || \
   cp /boot/config-$(uname -r) .config 2>/dev/null || \
   { echo "ERROR: Cannot find running kernel config"; exit 1; }
   ```

4. Prepare the build tree:

   ```bash
   make ARCH=$ARCH olddefconfig
   make ARCH=$ARCH modules_prepare
   ```

   **`modules_prepare` is required.** It generates the files needed to compile out-of-tree
   modules (`Module.symvers`, scripts, etc.) without building the entire kernel.

5. Set:

   ```bash
   KDIR=~/rpi-linux
   ```

---

## Step 3 — Fix Makefile paths

The Makefile defaults assume `KDIR=/lib/modules/$(uname -r)/build`. If your `KDIR` differs
(e.g. from Option B), you must pass it explicitly to every `make` invocation, or edit the
Makefile default:

```bash
cd /path/to/dd_player_linux_6

# Only if KDIR differs from the default:
sed -i "s|^KDIR ?= .*|KDIR ?= ${KDIR}|" Makefile
```

Also verify the `ARCH` default in the Makefile matches the Pi:

```bash
# For 32-bit Pi:
sed -i 's/^ARCH ?= arm64/ARCH ?= arm/' Makefile
```

No change needed for 64-bit — the default is already `arm64`.

---

## Step 4 — Build the module and overlay

```bash
cd /path/to/dd_player_linux_6
make KDIR=$KDIR ARCH=$ARCH
```

This builds two artifacts:

| Output                       | Description                    |
|------------------------------|--------------------------------|
| `snd-soc-ddplayer-dac.ko`   | Loadable kernel module         |
| `ddplayer-dac.dtbo`         | Compiled device tree overlay   |

**If the build fails**, check:
- `KDIR` points to a valid, prepared kernel build directory.
- The kernel version at `$KDIR` matches `uname -r` (for headers) or is the correct branch (for source).
- All prerequisites from Step 1 are installed.

---

## Step 5 — Install the module and overlay

```bash
cd /path/to/dd_player_linux_6
sudo make KDIR=$KDIR ARCH=$ARCH install
```

This does three things:
1. Installs `snd-soc-ddplayer-dac.ko` into `/lib/modules/$(uname -r)/`
2. Copies `ddplayer-dac.dtbo` into the overlays directory:
   - `/boot/firmware/overlays/` on Bookworm
   - `/boot/overlays/` on older RPi OS
3. Runs `depmod -a` to rebuild module dependency maps

### Verify installation:

```bash
# Module is findable:
modinfo snd-soc-ddplayer-dac

# Overlay is in place:
ls /boot/firmware/overlays/ddplayer-dac.dtbo 2>/dev/null || \
ls /boot/overlays/ddplayer-dac.dtbo
```

---

## Step 6 — Enable the overlay in config.txt

Determine which config.txt to edit:

```bash
# Bookworm:
CONFIG_TXT="/boot/firmware/config.txt"
# Older RPi OS:
# CONFIG_TXT="/boot/config.txt"

# Verify it exists:
ls "$CONFIG_TXT"
```

Add the overlay line (idempotent — won't add twice):

```bash
grep -q '^dtoverlay=ddplayer-dac' "$CONFIG_TXT" || \
  echo 'dtoverlay=ddplayer-dac' | sudo tee -a "$CONFIG_TXT"
```

---

## Step 7 — Reboot and verify

```bash
sudo reboot
```

After reboot:

```bash
# 1. Check the module loaded:
lsmod | grep ddplayer

# 2. Check kernel log for probe messages:
dmesg | grep -i ddplayer

# 3. Check ALSA sees the card:
aplay -l

# 4. If the module did NOT auto-load, load manually and check dmesg:
sudo modprobe snd-soc-ddplayer-dac
dmesg | tail -20
```

### Expected successful output:

`dmesg` should show:
```
snd-ddplayer-dac: Probing ddplayer DAC
```

`aplay -l` should list a card named `snd_rpi_ddplayer_dac`.

---

## Troubleshooting

### Module fails to load: "Invalid module format"
The module was built against a different kernel version than the running one.
- Re-check that `KDIR` matches `uname -r`.
- If you upgraded the kernel since building, rebuild the module.

### "Unknown symbol" errors in dmesg
Dependencies are missing. Check:
```bash
modprobe -v snd-soc-ddplayer-dac   # shows dependency chain
```
Ensure `snd-soc-core`, `snd-soc-pcm5102a`, and `snd-soc-bcm2835-i2s` are loadable.

### Overlay not applied: "dtoverlay: failed to apply"
- Verify GPIO pins in `ddplayer-dac.dts` don't conflict with other overlays.
- Check `/boot/firmware/config.txt` for conflicting `dtoverlay=` lines.

### No sound output
- Check `alsamixer` — unmute and raise volumes.
- Verify I2S wiring and clock GPIO connections.
- Test with: `speaker-test -c 2 -D plughw:CARD=sndrpiddplayerd`

### GPIO errors in dmesg: "Can't get clockXXXX from gpio"
The GPIO pin is in use by another driver/overlay, or the pin number in the DTS doesn't match
your hardware. Edit `ddplayer-dac.dts`, rebuild the overlay (`make dt`), reinstall, and reboot.

---

## Quick reference: full copy-paste workflow

For a clean Bookworm 64-bit RPi with kernel headers available:

```bash
# Prerequisites
sudo apt update && sudo apt install -y build-essential bc device-tree-compiler raspberrypi-kernel-headers

# Build
cd /path/to/dd_player_linux_6
make

# Install
sudo make install

# Enable
grep -q '^dtoverlay=ddplayer-dac' /boot/firmware/config.txt || \
  echo 'dtoverlay=ddplayer-dac' | sudo tee -a /boot/firmware/config.txt

# Reboot and verify
sudo reboot
# then: aplay -l && dmesg | grep ddplayer
```
