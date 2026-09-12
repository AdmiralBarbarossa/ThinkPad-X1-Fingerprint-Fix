# Lenovo ThinkPad X1 Series: Fingerprint Fix for Fedora 42+

A guide for **Goodix Match-on-Chip (MoC)** sensors (`27c6:6xxx`) found in X1 Carbon Gen 11–13 and X1 Yoga Gen 8+, running Fedora 42+ (Fedora 43+ / kernel 6.12+ for Gen 13 / Lunar Lake). The security hardening in §2 applies to any Fedora system; the driver steps are hardware-specific.

**Tested on:** Fedora 43–44 (Minimal), [River Compositor](https://codeberg.org/river/river) on [X1 Carbon Gen 13](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt), sensor [Goodix `27c6:658c`](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt/downloads/ds576964-goodix-fingerprint-reader-driver-for-windows-11-version-23h2-or-later-thinkpad?category=Fingerprint%20Reader).

| Model | Sensor | Notes |
|---|---|---|
| X1 Carbon Gen 1–5 | Validity (`138a:xxxx`) | Check [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html) first — Gen 2–3 sensors (`0017`, `0018`) work natively via libfprint's `vfs5011` driver. Gen 4–5 sensors (`003d`, `003f`) are not supported by libfprint; try `python-validity` ([GitHub](https://github.com/uunicorn/python-validity)) via COPR or source. |
| X1 Carbon Gen 6–9 | Synaptics Prometheus (`06cb:xxxx`) | Many PIDs now supported natively by libfprint — run `lsusb` and check [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html). Run `fwupdmgr update` first; skip the sleep fixes in this guide |
| X1 Carbon Gen 10 | Mixed Synaptics or Goodix | Run `fwupdmgr update` first — most issues are firmware-level |
| X1 Carbon Gen 14 | Likely Goodix MoC (PID unverified) | Run `lsusb` — if you see `27c6:xxxx` not listed below, run `sudo dnf update` and file a PID report |
| T / L / E Series (older) | ELAN legacy (`04f3:09xx`–`04f3:0c6e`) | Supported by libfprint's `elandev` driver; skip this guide's sleep/udev fixes |
| T / L / E Series (Gen 3+) | ELAN MoC (`04f3:0c7d`–`04f3:0cb2`) | Works out of the box with stock fprintd; skip this guide's sleep/udev fixes |
| T / L / E Series | FPC | `fpcmoc` driver supports 10 PIDs natively — check [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html); others have no Linux driver. Skip this guide's sleep/udev fixes. |

If you have any sensor that works with stock fprintd (ELAN, Synaptics, or other Goodix variants), you can skip the driver-specific sections and follow **§2 (Restrict Enrollment)** and **§4–§5** directly.

---

## 1) Identify Hardware

```bash
lsusb | grep -E -i "fingerprint|27c6|06cb|04f3|138a|10a5"
```

| Output | Vendor | Status |
|---|---|---|
| `27c6:6xxx` | Goodix MoC | **Compatible with this guide.** If your PID isn't listed at [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html), run `sudo dnf update` first — recent `libfprint` versions added support for newer variants. Note: `27c6:5xxx` PIDs are a separate non-MoC family not supported by libfprint. |
| `06cb:xxxx` | Synaptics (Prometheus) | **Likely works with stock fprintd** — libfprint supports 55+ Synaptics PIDs natively. Check your PID against [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html). Run `fwupdmgr update` first; skip the sleep and udev fixes in §6. |
| `04f3:0c7d`–`04f3:0cb2` | ELAN MoC | **Works with stock fprintd** via libfprint's `elanmoc` driver. This guide's Goodix-specific fixes (sleep unit, udev rule) do not apply — skip §6. Follow §2–§5 normally. |
| `04f3:09xx`–`04f3:0c6e` | ELAN legacy | **Works with stock fprintd** via libfprint's `elandev` driver. Not MoC; skip §6. Follow §2–§5 normally. |
| `138a:xxxx` | Validity | Check [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html) first — Gen 2–3 sensors (`0017`, `0018`) work natively via libfprint's `vfs5011` driver. Gen 4–5 sensors (`003d`, `003f`) are not supported by libfprint; try `python-validity` ([GitHub](https://github.com/uunicorn/python-validity)) via COPR or source. This guide's steps do not apply. |
| `10a5:xxxx` | FPC | 10 PIDs supported natively via libfprint's `fpcmoc` driver — check [fprint.freedesktop.org/supported-devices.html](https://fprint.freedesktop.org/supported-devices.html). Others have no Linux driver. |

---

## 2) Restrict Enrollment

By default, any active local user can enroll fingerprints by authenticating with their own password (`auth_self_keep` polkit policy). This rule tightens that to require root — enrollment is only possible via `sudo fprintd-enroll`. It also closes a PAM stacking risk: with `auth sufficient pam_fprintd.so` in the stack, a fingerprint scan satisfies *any* active PAM challenge, so restricting who can enroll limits the damage if the reader is abused or spoofed.

Check your current rules — if the directory is empty, no custom rule is set yet:
```bash
sudo ls -la /etc/polkit-1/rules.d/
```

Create the restriction:
```bash
sudo tee /etc/polkit-1/rules.d/50-net.reactivated.fprint.device.enroll.rules <<'EOF'
polkit.addRule(function (action, subject) {
    if (action.id == "net.reactivated.fprint.device.enroll") {
        return subject.user == "root" ? polkit.Result.YES : polkit.Result.NO;
    }
});
EOF
```

Verify it works — expected output is "Not authorized" or a prompt for the root/admin password:
```bash
pkcheck --action-id net.reactivated.fprint.device.enroll --process $$ --allow-user-interaction
```

> [!NOTE]
> This rule blocks enrollment via GNOME Settings / KDE's fingerprint panel — use `fprintd-enroll` (§4) instead. It also covers `fprintd-delete`: deleting prints requires root once this rule is active.

---

## 3) Clear Existing Prints

If you've previously attempted enrollment, the Goodix MoC chip may still hold data the OS can't see which causes `enroll-duplicate`. Clear it:

```bash
sudo fprintd-delete "$(whoami)"
# or, to also clear root:
sudo fprintd-delete root
```

---

## 4) Enrollment

```bash
sudo fprintd-enroll "$(whoami)"
```

> [!TIP]
> Don't swipe, use steady **taps**, done when you see `Enroll result: enroll-completed`.

> [!WARNING]
> Fingerprints are irrevocable. Unlike a password, a compromised fingerprint can't be changed. Treat it as a convenience layer, not a primary security mechanism.

Then enable fingerprint auth:

> [!NOTE]
> Don't manually edit `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth` — many Reddit posts suggest this, but Fedora manages these via `authselect` and manual edits are silently overwritten the next time `authselect apply-changes` runs or the package is upgraded.

```bash
sudo authselect enable-feature with-fingerprint
sudo authselect apply-changes
```

> [!NOTE]
> **Custom `local` profiles:** If `authselect current` shows `Profile ID: local`, confirm `with-fingerprint` is available before enabling it: `authselect list-features local`. If it's not listed, the feature flag will be silently ignored.

This adds `pam_fprintd.so` as a `sufficient` PAM module, with automatic fallback to password. Because `sufficient` means a tap satisfies *any* active PAM challenge on the system, keep that in mind when using the reader. If a misconfiguration locks you out, boot into rescue mode and run `authselect disable-feature with-fingerprint`.

---

## 5) Verification

```bash
systemctl status fprintd.service   # may show "inactive" — normal, it activates on demand
fprintd-verify                     # expected: "Verify result: verify-match (done)"
```

Test with sudo:
```bash
sudo -K && sudo ls   # should prompt: "Place your right index finger on the fingerprint reader"
```

For lock screens, run `hyprlock` (or your compositor's locker). Watch logs with `journalctl -f -u fprintd`.

---

## 6) Troubleshooting

### Sleep breakage
`fprintd` can break if the system suspends while the service is still active ([ArchWiki](https://wiki.archlinux.org/title/Fprint)). Fix: kill it before sleep.

```bash
sudo tee /etc/systemd/system/kill-fprintd.service <<'EOF'
[Unit]
Description=Kill fprintd before sleep
Before=sleep.target

[Service]
Type=oneshot
ExecStart=-/usr/bin/killall -w -q fprintd

[Install]
WantedBy=sleep.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable kill-fprintd.service
```

### Sensor disappears after wake (USB persistence)
The kernel is resetting USB power too aggressively. Create a udev rule — adjust IDs to match your `lsusb` output.

> [!NOTE]
> The `chmod 444` in this rule is a workaround: it makes the `power/persist` sysfs file read-only so the kernel can't reset it to `0` after wake. It works in practice but bypasses normal kernel power management. If you see unrelated USB power issues after applying this, remove the rule and reload.

```bash
sudo tee /etc/udev/rules.d/01-fingerprint.rules <<'EOF'
ACTION=="add", SUBSYSTEM=="usb", DRIVERS=="usb", ATTRS{idVendor}=="27c6", ATTRS{idProduct}=="658c", ATTR{power/persist}="1", RUN="/usr/bin/chmod 444 %S%p/../power/persist"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### Sleep state
```bash
cat /sys/power/mem_sleep
```

| Value | State | Notes |
|---|---|---|
| `[s2idle]` | Suspend-to-idle | Generally stable |
| `[deep]` | S3 sleep | Can cause "Unexpected error while suspending device" on some Goodix sensors |

If you're on `[deep]` and seeing sensor errors after wake, switch to `s2idle`:
```bash
sudo grubby --update-kernel=ALL --args="mem_sleep_default=s2idle"
```
Reboot, then verify with `cat /sys/power/mem_sleep` — `[s2idle]` should be selected.

### faillock interaction
If `with-faillock` is also enabled, a locked account cannot be unlocked by fingerprint — `pam_faillock preauth` runs as `required` before `pam_fprintd`, so its failure blocks `sufficient` from succeeding. Fingerprint failures themselves are not counted by faillock; for Goodix MoC sensors the chip enforces its own attempt limits on-hardware.

### Login keyring
Logging in with only a fingerprint leaves `gnome-keyring` / `kwallet` locked — they need your password to decrypt secrets. Use your password for the initial cold-boot login, then fingerprint for lock screens, `sudo`, and polkit prompts.

### Firmware updates
```bash
fwupdmgr refresh && fwupdmgr get-updates && fwupdmgr update
```

### Wayland compositors (River / Hyprland)
If `sudo` works but `hyprlock` / `swaylock` doesn't, check that `/etc/pam.d/hyprlock` contains:

```pam
auth include login
```

If the sensor is dead after waking, log in with your password, run `fprintd-verify`, and if it returns `Device not found`, restart the service:
```bash
sudo systemctl restart fprintd
```

> [!NOTE]
> **Xorg users:** This guide was written and tested on Wayland. The enrollment, polkit, sleep, and firmware steps apply equally on Xorg. The only untested area is §6 (Wayland Compositors) — Xorg lock screens (`i3lock`, `xscreensaver`, `slock`) each require their own `/etc/pam.d/<locker>` entry rather than the Wayland path described there. PRs covering this are welcome.

Thanks to [ArchWiki](https://wiki.archlinux.org) for the starting point and the [Reddit post](https://www.reddit.com/r/Fedora/comments/12dv9ce/i_finally_got_my_fingerprint_working_on_fedora_so/) by [@izerotwo](https://www.reddit.com/user/izerotwo/).
