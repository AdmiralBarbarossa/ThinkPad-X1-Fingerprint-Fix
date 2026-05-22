# Lenovo ThinkPad X1 Series: Fingerprint Fix for Fedora 40+

Optimized for **Goodix Match-on-Chip (MoC)** sensors (`27c6:xxxx`) found in X1 Carbon Gen 11–13 and X1 Yoga Gen 8+, running Fedora 40+ (Fedora 41+ for Gen 13 / Lunar Lake). The security hardening in Part 2 applies to any Fedora system; the driver steps are hardware-specific.

**Tested on:** Fedora 43 (Minimal), [River Compositor](https://codeberg.org/river/river) on [X1 Carbon Gen 13](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt), sensor [Goodix `27c6:658c`](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt/downloads/ds576964-goodix-fingerprint-reader-driver-for-windows-11-version-23h2-or-later-thinkpad?category=Fingerprint%20Reader).

> [!WARNING]
> Applying the driver fixes to incompatible sensors may cause `fprintd` to crash or hang.

| Model | Sensor | Notes |
|---|---|---|
| X1 Carbon Gen 1–9 | Validity (early gens) or Synaptics (Prometheus on Gen 6+) | Requires open-source reverse-engineered drivers like `python-validity`; this guide's driver fixes won't work |
| X1 Carbon Gen 10 | Mixed Synaptics or Goodix | Run `fwupdmgr update` first — most issues are firmware-level |
| T / L / E Series | ELAN (`04f3:xxxx`) or FPC | Hit-or-miss; skip the sleep/suspend fixes in this guide |

If you're on an older or unsupported model but have already installed the correct drivers, you can still follow **Part 2 (Restrict Enrollment)**.

---

## 1) Identify Hardware

```bash
lsusb | grep -E -i "fingerprint|27c6|06cb|04f3"
```

| Output | Vendor | Status |
|---|---|---|
| `27c6:xxxx` | Goodix | Compatible. If your ID isn't covered, run `sudo dnf update` first — recent `libfprint` versions added support for newer variants. |
| `06cb:xxxx` | Synaptics (Prometheus) | Partial. Run `fwupdmgr update` before anything else; skip the sleep scripts in §6. |
| `04f3:xxxx` / `138a:xxxx` | ELAN / Validity | Unsupported by this guide. Forcing Goodix config will crash `fprintd`. |

Linux drivers are not hosted on Lenovo's support site — they are delivered via `fwupd`.

---

## 2) Restrict Enrollment

By default, any user can enroll fingerprints without a password. We lock enrollment to `root` via polkit — also a hardening step against fingerprint-based PAM authentication abuse [(CVE-2024-37408)](https://www.cve.org/CVERecord?id=CVE-2024-37408), where `auth sufficient pam_fprintd.so` can allow a fingerprint scan to silently authorize unexpected privileged actions.

Check your current rules — if you only see `49-polkit-pkla-compat.rules`, no custom rule is set yet:
```bash
sudo ls -la /etc/polkit-1/rules.d/
```

Create the restriction:
```bash
sudo tee /etc/polkit-1/rules.d/50-net.reactivated.fprint.device.enroll.rules <<EOF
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

---

## 3) Clear Existing Prints

If you've previously attempted enrollment, the Goodix MoC chip may still hold data the OS can't see, causing `enroll-duplicate`. Clear it:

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
> Don't swipe — this sensor is capacitive. Use firm, steady **taps**, lifting your finger fully between each one. Done when you see `Enroll result: enroll-completed`.

Then enable fingerprint auth:

> [!CAUTION]
> Don't manually edit `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth` even though many forums posts on Reddit suggests that! Fedora manages these via `authselect`; manual edits are silently overwritten the next time `authselect apply-changes` runs or the `authselect` package is upgraded.

```bash
sudo authselect enable-feature with-fingerprint
sudo authselect apply-changes
```

This adds `pam_fprintd.so` as a `sufficient` PAM module, with automatic fallback to password.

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
sudo nano /etc/systemd/system/kill-fprintd.service
```

```ini
[Unit]
Description=Kill fprintd before sleep
Before=sleep.target

[Service]
Type=simple
ExecStart=/usr/bin/killall -q fprintd

[Install]
WantedBy=sleep.target
```

```bash
sudo systemctl enable kill-fprintd.service
```

### Sensor disappears after wake (USB persistence)
The kernel is resetting USB power too aggressively. Create a udev rule — adjust IDs to match your `lsusb` output:

```bash
sudo nano /etc/udev/rules.d/01-fingerprint.rules
```

```
ACTION=="add", SUBSYSTEM=="usb", DRIVERS=="usb", ATTRS{idVendor}=="27c6", ATTRS{idProduct}=="658c", ATTR{power/persist}="1", RUN="/usr/bin/chmod 444 %S%p/../power/persist"
```

```bash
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

Thanks to [ArchWiki](https://wiki.archlinux.org) for the starting point and the [Reddit post](https://www.reddit.com/r/Fedora/comments/12dv9ce/i_finally_got_my_fingerprint_working_on_fedora_so/) by [@izerotwo](https://www.reddit.com/user/izerotwo/). Suggestions and PRs welcome.

> [!NOTE]
> **Xorg users:** This guide was written and tested on Wayland. The enrollment, polkit, sleep, and firmware steps apply equally on Xorg. The only untested area is §6 (Wayland Compositors) — Xorg lock screens (`i3lock`, `xscreensaver`, `slock`) each require their own `/etc/pam.d/<locker>` entry rather than the Wayland path described there. PRs covering this are welcome.
