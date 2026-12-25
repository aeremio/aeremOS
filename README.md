# AeremOS
 
## Support
 
Need help, have questions, or want to chat with other users? Join the Discord:
 
[![Discord](https://img.shields.io/badge/Discord-Join%20Us-5865F2?logo=discord&logoColor=white)](https://discord.gg/j9URuAuuCK)
 
> ⚠️ **WARNING:** Use these images at your own risk. They have been tested and confirmed working on the author's own hardware, but there is no guarantee they will work the same way on every device or revision. Flashing custom firmware can brick your miner — proceed with caution, and always keep a backup of your original image if possible.
>
> **Do NOT attempt to update the kernel on these images.**
 
AeremOS is a Debian Bookworm (Kernel 6.18) based OS for repurposed Helium (IoT/Rockchip) miner hardware, built to run **Aerem-node** out of the box.
 
This project provides prebuilt AeremOS images and flashing instructions for a range of Helium miner devices based on Rockchip SoCs.
 
## Aerem-node Auto-Start
 
On boot, AeremOS automatically pulls the latest **Aerem-node** Docker image and starts the container — no manual setup required.
 
> ⏳ **First boot takes a few minutes.** The image has to download before Aerem-node starts. Leave the device powered on and connected to the internet until the container is up.
 
Check on it over SSH:
 
```bash
docker ps        # confirm the Aerem-node container is running
docker logs -f aerem   # follow its logs
```
 
## Supported Devices

| Miner               | SoC     | SD Boot Support | Boot Method               | Image Download | Loader File | Tutorial | Notes |
|----------------------|---------|:----------------:|----------------------------|-----------------|-------------|----------|-------------|
| Bobcat G280           | PX30    | ✅ Yes            | SD Card                    | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat280.img.xz) | — | — | |
| Bobcat G285           | RK3566  | ✅ Yes            | SD Card                    | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat285.img.xz) | — | — | |
| Bobcat G29x           | RK3566  | ❌ No             | Internal eMMC               | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat29x.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [290](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G290-Flashing.md) / [295](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G295-Flashing.md) | |
| Panther X2/MerryIOT   | RK3566  | ✅ Yes            | SD Card / Internal eMMC    | [SD](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Pantherx2-SD.img.xz) / [eMMC](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Pantherx2.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [SD](https://github.com/aeremio/aeremOS/blob/main/instructions/PantherX2-MerryIOT-EMMC-Install.md) / [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Pantherx2-MerryIOT-Flashing.md) | Loader is only needed for USB eMMC flashing. SD tutorial covers cloning SD to eMMC |
| Linxdot LD1001        | RK3566  | ❌ No             | Internal eMMC               | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-LinxdotLD1001.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [Tutorial](https://github.com/aeremio/aeremOS/blob/main/instructions/Linxdot-LD1001-Flashing.md) | Board Specific, see tutorial |
| Nebra RockPi          | RK3399  | ✅ Yes            | SD Card / Internal eMMC    | [SD Flasher](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi-Flasher-Edge.img.xz) / [eMMC](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3399_loader_v1.27.126.bin) | [SD](https://github.com/aeremio/aeremOS/blob/main/instructions/Rockpi-EMMC-Install.md) / [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Rockpi-Flashing.md) | Loader is only needed for USB eMMC flashing. SD Flasher writes to eMMC and needs stock balena firmware |
| Heltec HT-M2808       | RK3328  | ❌ No             | Internal eMMC               | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Heltec.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3328_loader_ddr333_v1.16.250.bin) | [Tutorial](https://github.com/aeremio/aeremOS/blob/main/instructions/Heltec-M2808-Flashing.md) | |
| Raspberry Pi Gateways | BCM27xx | ✅ Yes            | SD Card                    | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-RaspiOS.img.xz) | — | — | RaspiOS-based image |
 
> **Note:** Devices with "Internal eMMC" as their boot method must be flashed using RKDeveloptool/RKDevTool.exe with the corresponding loader file above.
 
## Default Credentials
 
All devices ship with the following default SSH login:
 
| Field    | Value  |
|----------|--------|
| Username | `root` |
| Password | `1234` |
 
> **Security Note:** Change the default password immediately after first boot with `passwd`.
 
 
## Requirements
 
- Host PC running Linux, macOS, or Windows
- microSD card for SD-boot devices: **32GB minimum, High Endurance, 80 MB/s+ write speed** (smaller or slower cards may fail to boot or wear out quickly under Docker/database writes)
- USB-A to USB-C (or applicable) cable for eMMC flashing
- [balenaEtcher](https://etcher.balena.io/) or `dd` for writing SD images
- [RKDeveloptool](https://github.com/rockchip-linux/rkdeveloptool) for eMMC flashing
- Internet connection on the miner (required for Aerem-node to pull its Docker image)
---
 
## SD Card Boot Instructions
 
Applies to: **Bobcat G280, Bobcat G285, Panther X2, Nebra RockPi, Raspberry Pi Gateways**
 
1. Download the appropriate image for your device from the [Releases](../../releases) page.
2. Decompress the image if it is archived (e.g. `.img.xz`):
```bash
   xz -d <imagename>.img.xz
```
3. Identify your SD card device node:
```bash
   lsblk
```
   Be certain you select the correct device (e.g. `/dev/sdX` or `/dev/mmcblkX`) — writing to the wrong disk will destroy data.
4. Write the image to the SD card:
```bash
   sudo dd if=<imagename>.img of=/dev/sdX bs=4M status=progress conv=fsync
```
5. Once complete, safely eject the card:
```bash
   sudo eject /dev/sdX
```
6. Insert the SD card into the miner and power it on. The device should boot AeremOS directly from the SD card, then pull and start Aerem-node automatically (allow a few minutes).
---
 
## eMMC Flashing Instructions (Bobcat 29x)
 
 
### 1. Install RKDeveloptool
 
```bash
git clone https://github.com/rockchip-linux/rkdeveloptool.git
cd rkdeveloptool
autoreconf -i
./configure
make
sudo make install
```
 
### 2. Enter Maskrom/Loader Mode
 
1. Power off the miner completely and disconnect the power supply.
2. Hold the recovery/maskrom button (or short the required pins per device documentation).
3. Connect the USB cable to the host PC while continuing to hold the button.
4. Apply power to the miner while still holding the button, then release after ~2–3 seconds.
### 3. Verify Device Detection
 
```bash
sudo rkdeveloptool ld
```
 
You should see the device listed as `Maskrom` or `Loader` mode.
 
### 4. Flash the Loader (if required)
 
```bash
sudo rkdeveloptool db <loader_file>.bin
```
 
### 5. Write the Image to eMMC
 
```bash
sudo rkdeveloptool wl 0 BobcatBookworm29x.img
```
 
### 6. Reset and Boot
 
```bash
sudo rkdeveloptool rd
```
 
Disconnect the USB cable and power-cycle the miner normally. It should boot AeremOS from the internal eMMC, then pull and start Aerem-node automatically (allow a few minutes).
 
---
 
## Troubleshooting
 
| Issue | Possible Cause | Fix |
|---|---|---|
| Device not detected by `rkdeveloptool ld` | Not in maskrom mode | Retry the button/timing sequence in step 2 |
| SD card not booting | Card not written correctly, or SD boot fused off | Re-write image; confirm device supports SD boot per the table above |
| Flash fails partway through eMMC write | Bad USB cable or port | Use a rated USB-C data cable and a direct (non-hub) USB port |
| Aerem-node not running after boot | Image still downloading, or no internet | Wait a few minutes, confirm network connectivity, then check `docker ps` |
