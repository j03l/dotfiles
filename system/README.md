# system/

Scripts that must be installed **root-owned into a system path**, rather than
symlinked into `~/.local/bin` like everything in `bin/`.

They live here instead of `bin/` for one reason: they are invoked with `sudo`.
A `sudo`-invoked script that is writable by your user is a privilege-escalation
path — anything that can write your dotfiles gets root. So the repo holds the
source of truth, and the matching `runs/` script installs a **copy** owned by
root with mode 755.

That means editing a script here does not change the installed copy. Re-run its
`runs/` script to push the change out.

| Script | Installed to | Installed by | Needs |
|--------|--------------|--------------|-------|
| `kfrgb-retry` | `/usr/local/bin/kfrgb-retry` | `runs/97-kfrgb` | `kfrgb` at `/usr/local/bin/kfrgb`; `i2c-tools`, `yad`, `lshw` (installed by `runs/97-kfrgb`) |
| `kfrgb.service` | `/etc/systemd/system/kfrgb.service` (enabled) | `runs/97-kfrgb` | `kfrgb-retry`; `i2c-dev` loaded at boot via `/etc/modules-load.d/i2c-dev.conf` (also written by `runs/97-kfrgb`) |
| `90-arc-b580-audio-no-d3cold.rules` | `/etc/udev/rules.d/90-arc-b580-audio-no-d3cold.rules` | `runs/98-arc-b580` | nothing; a no-op on machines without an Intel Arc B580 |

## kfrgb-retry

Wraps [kfrgb](https://github.com/KeyofBlueS/kfrgb) (GPL-3.0, by KeyofBlueS) to
drive the Kingston Fury RAM lighting. SMBus detection for one of the two sticks
on this board is intermittently flaky even with `--wait` tuning, so the wrapper
retries the whole call up to five times, stays silent on success, and prints
kfrgb's last output only if every attempt fails.

Driven by the `ramon` / `ramoff` aliases in `.zshrc`, and run as `kfrgb-retry on`
at every boot by `kfrgb.service`, since the sticks reset to rainbow on a cold boot.

**Machine-specific values** — `SMBUS=22` and `SLOTS=2,4` are correct for the
Gigabyte Z790 UD AX. On different hardware, find yours with
`kfrgb --list-smbus` and adjust.

**kfrgb itself is not vendored here.** It is a 116 KB third-party script under a
different licence, and it self-updates (note the `.bak-<version>` file it leaves
in `/opt/kfrgb`). `runs/97-kfrgb` checks for it and tells you how to install it
if missing, rather than shipping a stale copy.

## 90-arc-b580-audio-no-d3cold.rules

udev rule for the desktop with the **Intel Arc B580** (`lunter`). It is a config
file rather than a script, but the same root-owned-copy rule applies: udev reads
it as root, so it must not be user-writable.

**What it does.** Sets `d3cold_allowed=0` on the card's HDMI/DP audio function
(PCI `8086:e2f7`, bound to `snd_hda_intel`, unused here since audio goes over
USB). The GPU itself is untouched: it never runtime-suspends while it drives a
display.

**Why.** The monitor (ASUS VG27AQL5A, DisplayPort) drops its link when powered
off, so kwin removes the machine's only output. On power-on the link returns,
the audio function is resumed from D3cold before its link is up, and the switch
port above it (`8086:e2f1`) logs ~12 PCIe AER errors (Correctable + Uncorrectable
Non-Fatal, `UnsupReq`) plus `PME: Spurious native interrupt!` on the root port.
Plasma rebuilds the whole desktop at that same moment and has glitched. Seen on
kernels 7.3.0 and 7.3.1 (2026-11-05/06), so not tied to one kernel. Keeping the
function in D3hot keeps its config space reachable and avoids the race.

**Check it.** After the next monitor power-on:

```bash
cat /sys/bus/pci/devices/0000:04:00.0/d3cold_allowed   # 0 (address is lunter's)
journalctl -k -b | grep -c 'PCIe Bus Error'            # should stop growing
```

**If Plasma loses its output anyway** (monitor shows a stale frame, machine
still reachable over SSH, `kscreen-doctor -o` prints nothing from the session):
do a clean logout from SSH rather than a TTY login. A VT switch away and back
is what left kwin with zero outputs on 2026-11-06, and `plasmashell` run from
SSH just coredumps because it has no display.

```bash
export XDG_RUNTIME_DIR=/run/user/1000 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
qdbus6 org.kde.Shutdown /Shutdown org.kde.Shutdown.logout   # ~2 min while apps close
```

plasmalogin then starts a fresh greeter.

**Monitor firmware (check this first).** The VG27AQL5A has vendor firmware
for exactly this: MCM105 (2026-03-23) "Improved DP handshake reliability with
various GPUs when operating at maximum QHD refresh rates" (this monitor runs
2560x1440@210 Hz HDR over DP). The unit (made 2025 week 22) reports MCM103 over
DDC/CI, so it is two releases behind. Read the version from Linux without root:

```bash
ddcutil getvcp ff --display 1      # ml=0x67 -> 103 -> MCM103 (confirm: OSD > System Setup > Information)
```

Download (4.46 MB, SHA-256 5BF6F1F4F7FBDE01351B30785067F80768BBD387C7AF98634C86461B5079EAFD):
<https://dlcdnets.asus.com/pub/ASUS/LCD%20Monitors/VG27AQL5A/ASUS_VG27AQL5A_MCM105.zip>
(listed at <https://www.asus.com/supportonly/vg27aql5a/helpdesk_bios/>).
Flashing is Windows-only (ASUS FirmwareOneKeyUpdate): a Windows PC must drive
the monitor over DP/HDMI (the tool switches the scaler to USB update mode via
DDC/CI) with a USB-C cable to the rear "service only" Type-C port. Use the DP
cable for the update; one owner's update stalled at 19% over a bad HDMI cable.
Do not cut power mid-flash. A community Linux flasher exists for a different
ASUS model (github.com/iCoRe12/xg27ucg-linux-updater, same GCREADER engine)
but is model-locked; not worth the brick risk here.

**If the rule and the firmware are not enough.** Searched upstream (drm/xe
tracker, lore, KDE bugs, ROG forum) on 2026-11-06: nothing B580-specific covers
this, so these are the fallbacks in order of cost. None is applied.

1. Keep the audio function in D0 outright by changing the rule's assignment to
   `ATTR{power/control}="on"`. Note `snd_hda_intel.power_save=0` is *not* this:
   it is already 0 here, and the HDMI codec on a discrete GPU still autosuspends
   after 3 s regardless (`auto_runtime_pm`), so that often-suggested knob is a
   no-op.
2. Monitor OSD: the VG27AQL5A has **no** DisplayPort Deep Sleep setting (that
   is a PG-series option). Input Select → Auto Input Detection → Off is the only
   candidate, unconfirmed. DisplayPort Stream 1.2 is not an option at
   1440p/210 Hz HDR.
3. Stop the output disappearing at all: force the connector connected with
   `video=DP-2:e drm.edid_firmware=DP-2:edid/vg27aql5a.bin` on the kernel
   command line (`/etc/default/limine`), the EDID saved from
   `/sys/class/drm/card0-DP-2/edid` (384 bytes) to `/usr/lib/firmware/edid/`
   and added to the initramfs `FILES`. kwin then never loses the output, but
   if link training fails on power-on there is no hotplug event to recover
   from, so keep an SSH session handy the first time.
