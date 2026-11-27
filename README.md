<div align="center">

# Div-Linuwu-Sense

**Acer Nitro and Predator hardware controls for Linux**

Fan speeds · Thermal profiles · Four-zone RGB · Battery charge limits

[Get started](#install) · [Nitro V 16S support](#acer-nitro-v-16s-anv16s-71) · [Command reference](#command-reference) · [Modern DAMX](https://github.com/neryaAthlan/modern-damx)

</div>

Div-Linuwu-Sense is an unofficial Linux kernel module that exposes Acer laptop
controls through ACPI/WMI and sysfs. This fork adds a model entry for the
**Acer Nitro V 16S (ANV16S-71)** and a management script that can register the
module with DKMS for kernel upgrades. [Upstream Linuwu Sense](https://github.com/0x7375646F/Linuwu-Sense)

Use the script for terminal control, or pair the driver with the native Rust
and GTK app for live monitoring and a boot preset. [Modern DAMX](https://github.com/neryaAthlan/modern-damx)

## Install

The fork supports both platform profile APIs used by Linux 6.12 and newer.
The ANV16S-71 was verified on Debian 13 with Linux 6.12.115. You need the
headers for the kernel you are running.

**Debian or Ubuntu**

```sh
sudo apt install build-essential git dkms "linux-headers-$(uname -r)"
```

**Arch Linux**

Install `base-devel`, `git`, `dkms`, and the headers for your kernel.
For the standard Arch kernel, the headers package is `linux-headers`.
For `linux-lts`, use `linux-lts-headers`.

**Build and load the module**

```sh
git clone https://github.com/neryaAthlan/Div-Linuwu-Sense.git
cd Div-Linuwu-Sense
sudo ./linuwu-sense.sh install
./linuwu-sense.sh status
```

The installer builds the module, switches the Acer WMI device from the stock
`acer_wmi` driver to `linuwu_sense`, configures loading at boot and unloading
at shutdown, and sets up group access where supported. Log out and back in
if the installer added your user to the `linuwu_sense` group.

> This module uses reverse engineered firmware calls. Controls vary by Acer
> model. With Secure Boot enabled, the module must be signed with a key
> trusted by your machine.

### Kernel upgrades and removal

With DKMS installed, the script registers `linuwu_sense/1.0.0` so the module
can be rebuilt automatically when a new kernel and its headers are installed.
Run the installer again after updating the source checkout to refresh the
source that DKMS builds. Without DKMS, the script installs for the running
kernel only.

```sh
dkms status -m linuwu_sense
sudo ./linuwu-sense.sh uninstall
```

The uninstall command removes the fork's installation and restores
`acer_wmi`. If you prefer manual builds, the Makefile also offers `make`,
`make install`, and `make uninstall`, without DKMS registration.

## Acer Nitro V 16S (ANV16S-71)

The driver matches this model through DMI and exposes the NitroSense v4
layout under `nitro_sense`, along with the `four_zoned_kb` attributes.

| Control | Observed behavior |
| --- | --- |
| **Thermal profiles** | The firmware reports `low-power`, `quiet`, `balanced`, `balanced-performance`, and `performance` (Turbo). On battery it rejects Quiet, Balanced Performance, and Turbo. |
| **CPU and GPU fans** | Manual and automatic speeds work. Live RPM is available through hwmon as `fan1_input` and `fan2_input`. |
| **Battery** | The 80% charge limit and USB charging controls work. The calibration state can be read. A full calibration cycle has not been exercised. |
| **Keyboard timeout** | Reads and writes an idle duration. Use `0` to disable it or `1`–`255` for seconds. Use `30` for a 30-second timeout. |
| **Four-zone RGB** | The driver exposes WMI RGB attributes. On the tested ENEK5130 keyboard, use Modern DAMX's direct HID path for visible per-zone colors and boot restoration. |
| **Boot sound and LCD** | Boot sound can be read and changed. LCD override accepts writes but reads back as `-1` on this model. |

Per-key RGB is outside this driver's four-zone interface. The dedicated
NitroSense launch button produced no input event on the tested ANV16S-71 and
is unavailable for remapping with this setup.

If you previously set `enable_all=1` or `nitro_v4=1` for this laptop, remove
those specific options from the relevant file in `/etc/modprobe.d/` and
reload the module. Those overrides bypass the native DMI match and its
firmware profile detection.

```sh
cat /sys/class/dmi/id/product_name
sudo journalctl -k -b -g 'linuwu_sense|thermal profiles'
ls /sys/module/linuwu_sense/drivers/platform:acer-wmi/acer-wmi/
```

## Command reference

Use `status` to see the loaded module and detected settings. Run a write
with `sudo` if the attribute is root-only on your model. On the ANV16S-71,
this includes the keyboard timeout, boot sound, and LCD override.

```sh
./linuwu-sense.sh status
./linuwu-sense.sh get fan-speed
sudo ./linuwu-sense.sh set fan-speed 50,70
sudo ./linuwu-sense.sh set fan-speed 0,0
sudo ./linuwu-sense.sh set backlight-timeout 60
```

| Setting | Value |
| --- | --- |
| `platform-profile` | A choice listed in `/sys/firmware/acpi/platform_profile_choices`. |
| `fan-speed` | CPU and GPU percentages, `0`–`100`. Use `0` to return a fan to automatic control. |
| `battery-limiter` | `1` to enable the 80% charge limit, `0` to disable it. |
| `battery-calibration` | `1` to start a full charge and discharge cycle, `0` to stop it. Keep AC power connected during calibration. |
| `usb-charging` | `0` disables charging while the laptop is off. `10`, `20`, or `30` sets the battery percentage at which it cuts off. |
| `backlight-timeout` | `0` disables the idle timeout. `1`–`255` sets the delay in seconds. |
| `boot-animation-sound`, `lcd-override` | `1` to enable, `0` to disable. |
| `per-zone-mode` | Four six-digit RGB colors and brightness from `0` to `100`. |
| `four-zone-mode` | `mode,speed,brightness,direction,r,g,b` on hardware that supports WMI lighting effects. |

On models where WMI controls the LEDs, set each zone independently or choose
a firmware effect:

```sh
sudo ./linuwu-sense.sh set per-zone-mode 4287f5,ff5733,33ff57,ffffff,80
sudo ./linuwu-sense.sh set four-zone-mode 3,1,80,2,0,0,0
```

Effect IDs are `0` Static, `1` Breathing, `2` Neon, `3` Wave,
`4` Shifting, `5` Zoom, `6` Meteor, and `7` Twinkling. Speed is
`0`–`9`, brightness is `0`–`100`, and RGB channels are `0`–`255`.
Wave and Shifting use direction `1` or `2`.

The sysfs base is `/sys/module/linuwu_sense/drivers/platform:acer-wmi/acer-wmi/`.
Model controls appear under `nitro_sense` or `predator_sense`, while the
RGB attributes appear under `four_zoned_kb` when offered. The management
script discovers the model directory automatically. It also provides
`build`, `clean`, `reload`, and `reinstall` commands.

## Credits

This fork is maintained by Nerya Athlan and builds on Linuwu Sense, Linux's
Acer WMI driver, and earlier Acer RGB work. [Linuwu Sense](https://github.com/0x7375646F/Linuwu-Sense) · [Acer Predator Turbo and RGB module](https://github.com/JafarAkhondali/acer-predator-turbo-and-rgb-keyboard-linux-module) · [Original DAMX](https://github.com/PXDiv/Div-Acer-Manager-Max)

[GNU General Public License v3.0](LICENSE)
