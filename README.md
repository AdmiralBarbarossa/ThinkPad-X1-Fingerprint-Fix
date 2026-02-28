# Lenovo ThinkPad X1 Series: Fingerprint Fix for Fedora 40+

## Compatibility & Warning

This guide is optimized for the **Goodix Match-on-Chip (MoC)** sensors found in modern ThinkPads. While the security configuration (Part 2) is universal for Fedora, the driver fixes (Part 1 & 3) are hardware-dependent.

### Target Audience 
* **Device:** ThinkPad X1 Carbon **Gen 11, Gen 12, Gen 13**; X1 Yoga **Gen 8+**.
* **Hardware:** Goodix MoC Sensors (IDs starting with `27c6:`).
* **OS:** Fedora Workstation 40 or newer (Fedora 41+ recommended for Gen 13/Lunar Lake support).

> [!WARNING]
> Applying the driver fixes below to incompatible sensors may cause `fprintd` to crash or hang.

* **ThinkPad X1 Carbon Gen 1 - Gen 9:**
    * **Sensor:** Synaptics ("Prometheus") or Validity.
    * **Why it fails:** These use a completely different communication protocol. They require proprietary driver forks like `python-validity` or `fprintd-clients-pam`. Standard `libfprint` may not work.
* **ThinkPad X1 Carbon Gen 10:**
    * **Sensor:** Mixed (Synaptics or Goodix).
    * **Solution:** Most Gen 10 issues are solved solely by firmware updates. Run `fwupdmgr update` before attempting manual fixes.
* **ThinkPad T / L / E Series:**
    * **Sensor:** Often ELAN (`04f3:xxxx`) or FPC.
    * **Status:** Support is hit-or-miss. Do not use the "Sleep/Suspend" fixes in this guide for these models.

> [!NOTE]
> **Universal Utility:** If you have an older model (Gen 9 or T-series) and have *already* installed the correct drivers for your specific sensor, you **CAN** still follow **Section 2 (Restrict Enrollment)** of this guide to safely configure Fedora's authentication system.

**Tested on:** Fedora 43 (Minimal), [River Compositor](https://codeberg.org/river/river) on [Lenovo X1 Carbon Gen 13](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt), [Goodix (`27c6:658c`)](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-13th-gen-type-21ns-21nt/downloads/ds576964-goodix-fingerprint-reader-driver-for-windows-11-version-23h2-or-later-thinkpad?category=Fingerprint%20Reader).

---

## 1) Identify Your Hardware

ThinkPad laptops source fingerprint readers from three different manufacturers (Goodix, Synaptics, ELAN). They are **not** interchangeable.

Run the following in your terminal to confirm your sensor vendor:

```bash
lsusb | grep -E -i "fingerprint|27c6|06cb|04f3"
```

### Analyze Your Output

#### Goodix (Compatible)

* **Output:** `ID 27c6:658c` (or similar `27c6:xxxx`)
* *Note:* If your ID is `27c6:658c`, you have the standard MoC model. If you see a newer ID, ensure your system is fully updated (`sudo dnf update`) as recent `libfprint` versions have added support for these variants.

#### Synaptics (Partial)

* **Output:** `ID 06cb:xxxx` (e.g., Synaptics Prometheus)
* **Do NOT** use the "Sleep Breakage" scripts in Section 6.
* You can follow the Security/Authselect (Section 2) part of this guide, but you must first run `fwupdmgr update` to ensure your firmware is patched. Synaptics sensors often fail on Linux due to outdated firmware.

#### ELAN / Validity (Unsupported)

* **Output:** `ID 04f3:xxxx Elan Microelectronics Corp.` or `ID 138a:0090 Validity Sensors`
* This guide's driver fixes will not work. These sensors often require completely different, reverse-engineered drivers (like `libfprint-tod`). Attempting to force standard Goodix configurations may cause the `fprintd` service to crash repeatedly.

> [!NOTE]
> On Lenovo's support site, you might see both Goodix and Synaptics drivers listed. Linux drivers are generally **not** hosted there; they are delivered via `fwupd` (Linux Vendor Firmware Service).
---




## 2) Restrict Enrollment (Security First)

Fedora's `authselect` configuration is designed to prevent "fingerprint hijacking." The system is configured so that the fingerprint is checked **first** as a `sufficient` method. If it fails or you press `Ctrl+C`, it falls back to the password, ensuring you are never locked out.

However, by default, users may enroll new fingerprints without a password. To prevent unauthorized enrollment and comply with security recommendations [(CVE-2024-37408)](https://www.cve.org/CVERecord?id=CVE-2024-37408), we must restrict enrollment to `root`.

We will use **`authselect`** to manage PAM and **`polkit`** to restrict hardware access.

### 1. Check Existing Rules
Check your current Polkit rules:
```bash
sudo ls -la /etc/polkit-1/rules.d/
```
If you only see `49-polkit-pkla-compat.rules`, you are using the default bridge for older configurations and are **not** yet following the security recommendation.

### 2. Create the Security Rule
Create a custom rule file to enforce root authorization for enrollment:

```bash
sudo tee /etc/polkit-1/rules.d/50-net.reactivated.fprint.device.enroll.rules <<EOF
polkit.addRule(function (action, subject) {
    if (action.id == "net.reactivated.fprint.device.enroll") {
        return subject.user == "root" ? polkit.Result.YES : polkit.Result.NO;
    }
});
EOF
```

### 3. Verify the Restriction
Simulate an enrollment request to ensure Polkit denies unauthorized access:

```bash
pkcheck --action-id net.reactivated.fprint.device.enroll --process $$ --allow-user-interaction
```

**Expected Output:** A "Not authorized" message or a prompt asking for the **root/admin password**.

---

## 3) Clear Existing Prints (The "Duplicate" Fix)

If you previously tried to enroll fingerprints and failed, the Goodix **Match-on-Chip (MoC)** storage might still hold data that the OS cannot see, leading to `Enroll result: enroll-duplicate`.

Run these lines to clear the hardware storage for your session:

```bash
# Delete for current user only
sudo fprintd-delete "$(whoami)"

# OR, if you really need to clear root as well:
sudo fprintd-delete root
```

---

## 4) Enrollment

Enroll your finger using the following command:

```bash
sudo fprintd-enroll "$(whoami)"
```

> [!TIP]
> Older Linux guides often suggest "swiping." **Do not swipe.** This Goodix sensor is capacitive (like a smartphone). Use firm, steady **taps**. Lift your finger completely and press again when prompted. Successful completion should conclude with `Enroll result: enroll-completed`.

### Enable Authentication (The Fedora Way)

> [!CAUTION]
> Many guides or forum discussions may suggest manually editing `/etc/pam.d/system-auth` or `/etc/pam.d/system-local-login`. **On Fedora, NEVER EVER do this.** Fedora uses `authselect`. Manual edits will be overwritten by system updates.

1.  Enable the fingerprint feature in your current profile:
    ```bash
    sudo authselect enable-feature with-fingerprint
    ```

2.  Apply changes to regenerate the PAM files correctly:
    ```bash
    sudo authselect apply-changes
    ```

This successfully adds `pam_fprintd.so` as a `sufficient` module, therefore, allows the system to fall back to a password if the fingerprint fails.

---

## 5) Verification

Check the service status:
```bash
systemctl status fprintd.service
```
*Note: The service may appear to start and then deactivate. This is normal; `fprintd` activates on demand to save power.*

Verify that the hardware and PAM stack are communicating properly:
```bash
fprintd-verify
```
**Successful output:** `Verify result: verify-match (done)`

Then, test it with `sudo`. Open a new terminal and run:
```bash
sudo -K && sudo ls
```
You should see: `Place your right index finger on the fingerprint reader`.

**Optional Testing:**
* **Lock Screen:** Run `hyprlock` (or your compositor's locker) to test unlocking.
* **Logs:** Watch the logs in another terminal: `journalctl -f -u fprintd`

---

## 6) Troubleshooting

### 6.1) The "Sleep Breakage" Issue
The [ArchWiki](https://wiki.archlinux.org/title/Fprint) notes that `fprintd` can break if the system sleeps while the service is still active. Fedora users can solve this by creating a systemd "kill" service.

1.  Create the service:
    ```bash
    sudo nano /etc/systemd/system/kill-fprintd.service
    ```

2.  Add this content:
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

3.  Enable the service:
    ```bash
    sudo systemctl enable kill-fprintd.service
    ```

### 6.2) USB Persistence (The "Device Not Found" Fix)
If your sensor disappears from the bus after waking up, the kernel is likely resetting the USB power state too aggressively.

1.  Create the rule:
    ```bash
    sudo nano /etc/udev/rules.d/01-fingerprint.rules
    ```

2.  Paste the following (Ensure the IDs match your `lsusb` output):
    ```udev
    ACTION=="add", SUBSYSTEM=="usb", DRIVERS=="usb", ATTRS{idVendor}=="27c6", ATTRS{idProduct}=="658c", ATTR{power/persist}="1", RUN="/usr/bin/chmod 444 %S%p/../power/persist"
    ```

3.  Apply:
    ```bash
    sudo udevadm control --reload-rules && sudo udevadm trigger
    ```

### 6.3) fprintd Sleep Compatibility
To check your sleep state and ensure you are following stability recommendations, run:

```bash
cat /sys/power/mem_sleep
```

* `[s2idle]`: You are using Modern Standby.
* `[deep]`: You are using S3 sleep. S3 can cause "Unexpected error while suspending device" on some Goodix sensors.

### 6.4) The Keyring "Catch"
One detail Fedora users often encounter is the login keyring. If you log in using only a fingerprint, `gnome-keyring` or `kwallet` cannot unlock automatically because they require your actual password to decrypt secrets.

**Recommendation:** Use your password for the initial cold boot login to unlock your keyring, and save the fingerprint for lock screens, `sudo`, and polkit prompts.

### 6.5) Hardware Maintenance
Fedora is the primary platform for `fwupd`. If your reader is acting up, check for firmware updates:

```bash
fwupdmgr refresh
fwupdmgr get-updates
fwupdmgr update
```

### 6.6) Wayland Compositors (River/Hyprland)
If `sudo` works but your lock screen (`hyprlock`, `swaylock`) does not:

1.  **Check the PAM Include:**
    Ensure `/etc/pam.d/hyprlock` contains:
    ```pam
    auth include login
    ```
    Note: "`include login`" is often safer than "`include system-auth`" for lock screens.

2.  **The "Goodix Sleep" Bug:**
    If the sensor is dead after waking up:
    1.  Log in with your password.
    2.  Run `fprintd-verify`.
    3.  If it says `Device not found`, the sensor failed to initialize. Try restarting the service: `sudo systemctl restart fprintd`.

---

Many thanks to [Archwiki](https://wiki.archlinux.org) for giving a guideline and starting point, and the [Reddit post](https://www.reddit.com/r/Fedora/comments/12dv9ce/i_finally_got_my_fingerprint_working_on_fedora_so/) by [@izerotwo](https://www.reddit.com/user/izerotwo/)

Grammar, punctuation checks, and consistency of markdown formatting throughout the file were made with the help of Google Gemini 3.1 model.

I would appreciate any suggestions and improvements; feel free to raise an issue or contribute. Especially for Xorg.
