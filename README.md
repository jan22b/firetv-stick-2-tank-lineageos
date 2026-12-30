# Fire TV Stick 2 (tank) → LineageOS

Convert a **2nd-generation Amazon Fire TV Stick** (codename `tank`) from Fire OS to **LineageOS 12.1 (Android 5.1)**: a clean, ad-free, Google-free Android TV on hardware you already own.

This guide bundles the existing original guides and adds practical notes from a real run. The heavy lifting is done by the scripts in [`kerta1n/tank-convert`](https://github.com/kerta1n/tank-convert). **Read the whole thing once before you start.**

🇩🇪 Eine deutsche Fassung gibt es in [README.de.md](README.de.md).

![Flashing flow](flow.png)

> [!WARNING]
> Unlocking the bootloader and flashing is done at your own risk and can brick the stick. It voids Amazon's warranty. Only do this with hardware you own.

---

## Is my stick supported?

Only the **Fire TV Stick 2nd gen (`tank`)**, and only while it still runs a **Fire OS version older than 7.2.7.3**. If the stick is already newer, this exploit will not unlock it. Other sticks (Lite, 3rd gen "sheldon", etc.) need different guides.

---

## What you need

**Hardware**
- Fire TV Stick 2nd gen
- Micro-USB **data** cable (not a charge-only cable)
- Something conductive to short two points: tweezers, a paperclip, or a piece of wire (a twist-tie works)
- Something to open the case (a butter knife or a guitar pick)
- A remote **with a Power button**, or a TV with **HDMI-CEC**. Alternatively a **USB-OTG hub with a keyboard** (and optionally a mouse)

**Software**
- A **Linux** machine or live USB (e.g. Ubuntu). The exploit needs direct hardware access and does not run reliably on Windows/macOS.
- `git`, `python3`, `python3-serial`, `adb`, `fastboot`
- **ModemManager must be disabled**, or it grabs the serial port and the exploit fails.

**Downloads**
- The LineageOS zip with `UNOFFICIAL` in its name from the [tank-convert releases](https://github.com/kerta1n/tank-convert/releases)
- Optionally a matching **OpenGAPPS** zip if you want Google services (Play Store, Assistant)

---

## Step 0: Prepare Linux

```bash
sudo apt update
sudo apt install -y git python3 python3-serial adb fastboot
sudo systemctl mask --now ModemManager
git clone https://github.com/kerta1n/tank-convert.git
cd tank-convert/amonet-tank-v1.2.2/amonet
chmod +x *.sh
```

Then download the LineageOS zip (and optionally OpenGAPPS) into the `tank-convert` folder.

> On some distributions the packages are called `android-tools-adb` and `android-tools-fastboot` instead of `adb`/`fastboot`.

---

## Step 1: Open the case and find the short point

1. Pry off the plastic case. Underneath sits a metal frame over the CPU and the storage chip.
2. Remove the metal cover over the storage chip. The **short point** is underneath it.
3. You need to bridge the **`CLK`** and **`GND`** (ground) points. The exact location is shown in the photo in the XDA guide: **[short point photo](https://xdaforums.com/attachments/fire-tv-stick-2-tank-jpg.4730951/)**.
4. For ground you can also just hook the wire onto the soldered **metal frame / heatsink** on the board — that is GND too.

![My bench during the exploit: the opened stick, the metal shield removed, the ground wire on the board, a USB-OTG hub and Ubuntu ready. The tablet shows the marked CLK/GND points. The monitors are blurred for privacy.](workbench.jpg)

Full illustrated hardware guide:
**[XDA: Unlock / Root / TWRP / Unbrick Fire TV Stick 2nd gen (tank)](https://xdaforums.com/t/unlock-root-twrp-unbrick-fire-tv-stick-2nd-gen-tank.3907002/)**

> [!NOTE]
> I deliberately do **not** redraw the pin locations here. Shorting the wrong points can damage the stick, so always use the original photo above as your reference.

---

## Step 2: Run the exploit (bootrom)

The order matters: start the script **first**, then apply the short and plug in the stick, so it lands in the bootrom instead of the normal preloader.

```bash
sudo ./bootrom-step.sh
```

The script prints `Waiting for bootrom`. Now:

1. Short `CLK` and `GND`.
2. Plug the stick into the Linux machine via micro-USB.
3. Once the script has found the port and starts working, it will eventually print **"Remove the short and press Enter"**. Only then remove the short and press Enter.

The script flashes lk-payload, TZ, LK, microloader and preloader in turn, then reboots into an **unlocked fastboot** state.

> [!TIP]
> **Practical pitfalls:**
> - Stuck at `Waiting for bootrom`? Abort, unplug, and restart step 2. Usually the short isn't seated properly or wasn't held long enough.
> - **"downgrade failure"**: comment out the `if` block on lines 114–116 in `amonet/modules/main.py` and try again.
> - Really make sure **ModemManager** is disabled (Step 0), otherwise the serial port is blocked.

---

## Step 3: Boot into TWRP

After the reboot into fastboot:

```bash
sudo ./fastboot-step.sh
```

This flashes TWRP into the recovery and boots the stick into **TWRP** (the recovery UI).

> **Can't get into fastboot?** Use the bundled `gpt-fix-tank` folder as described [here](https://xdaforums.com/t/unlock-root-twrp-unbrick-fire-tv-stick-2nd-gen-tank.3907002/post-79056952). If the `gpt` fix fails repeatedly and your short was definitely correct, delete and re-clone the repo and retry the exploit without the fix.

---

## Step 4: Flash LineageOS

In TWRP (controlled via a USB-OTG keyboard or, if active, HDMI-CEC):

1. **Wipe** Data, System and Cache.
2. Flash the **LineageOS zip** (via the TWRP file picker or `adb sideload`).
3. Right after, **without rebooting**, optionally flash the **OpenGAPPS zip**.
4. Reboot.

`adb sideload` from Linux:

```bash
adb sideload lineage-12.1-UNOFFICIAL-tank.zip
```

Original thread with all details:
**[XDA: ROM Unlocked tank LineageOS 12.1](https://xdaforums.com/t/rom-unlocked-tank-lineageos-12-1.3961110/)**

> [!IMPORTANT]
> Do **not** copy APKs into storage while in TWRP. They end up owned by `root` and can't be deleted under LineageOS unless you root the stick.

---

## Step 5: First boot and control

The first boot ("Optimizing apps") can take a while. When it's done you land on the LineageOS setup:

![LineageOS first boot](lineageos-setup.png)

**Remote:** The old Gen-1 remote without a Power button is **not** detected, because it uses WiFi Direct, which LineageOS doesn't scan for during setup. So you need one of:
- a remote **with a Power button** (Bluetooth), **or**
- a TV with **HDMI-CEC** (test with the arrow keys on the TV remote), **or**
- a **USB-OTG hub with a keyboard**.

> **"Optimizing apps" taking forever, or need to get back into TWRP?** Run `sudo ./boot-recovery.sh` and plug the stick into the Linux machine **after** you run it.

---

## ADB over the network

Under LineageOS, **ADB over network is on by default**. You still have to accept the pairing prompt on screen the first time (hence HDMI-CEC or a USB keyboard at first boot). Then:

```bash
adb connect <stick-ip>:5555
adb shell
```

**ADB over USB** only works at first boot if you copied your RSA key in TWRP beforehand:

```bash
cd ~/.android
adb push adbkey.pub /data/misc/adb/adb_keys
adb shell reboot
```

(On Windows the `.android` folder is in `%USERPROFILE%`.)

---

## Handy adb commands

If no remote is reachable, you can drive the stick entirely over adb:

```bash
adb shell input keyevent 4    # Back
adb shell input keyevent 22   # D-pad right
adb shell input keyevent 23   # Enter / OK
adb shell input keyevent 3    # Home
```

---

## Apps

- **SmartTube** (ad-free YouTube) ships with the repo; pull the latest version from the [official repo](https://github.com/yuliskov/SmartTube).
- **Prime Video, Disney+, Netflix** are partly unavailable on the Play Store for this device; the repo ships working APKs plus `install.sh`/`remove.sh` under `apks/`.
- More APKs: [esc0rtd3w/firestick-loader](https://github.com/esc0rtd3w/firestick-loader).

---

## Newer builds (optional)

There is a **LineageOS 14.1 (Android 7)** build by R0rt1z2. Not fully stable yet (Netflix and Dolby misbehave). If you want it, do **not** use the zip from releases; download LOS and GAPPS from [amazon-oss/releases (lineage-14.1-tank-v0.1)](https://github.com/amazon-oss/releases/releases/tag/lineage-14.1-tank-v0.1) instead.

---

## Credits

The exploit and ROMs come from the XDA and GitHub community:
[k4y0z](https://github.com/k4y0z), [xyzz](https://github.com/xyzz), [diegocr](https://github.com/diegocr), [R0rt1z2](https://github.com/R0rt1z2), and [kerta1n](https://github.com/kerta1n) for the bundled `tank-convert` repo. This write-up only collects and links their work; all original credit is theirs.

## License

This guide (text and the flow diagram) is released under the [MIT License](LICENSE). It links to third-party tools and ROMs that have their own licenses.
