# AeremOS
 
AeremOS is a Debian-based OS for repurposed Helium (IoT/Rockchip) miner hardware, built to run **Aerem-node** out of the box.
 
This project provides prebuilt AeremOS images and flashing instructions for a range of Helium miners, mostly based on Rockchip SoCs.
 
## Which Version Should I Use?
 
**Use [AeremOS Edge](#aeremos-edge-recommended).** It is the recommended version for all new installs.
 
| | AeremOS Edge ⭐ | AeremOS |
|---|---|---|
| **Recommended** | ✅ **Yes** | Only if Edge doesn't work on your device |
| **Debian** | 13 (Trixie) | 12 (Bookworm) |
| **Kernel** | 7.3.10 | 6.18 |
| **Aerem-node auto-start** | ✅ Yes | ✅ Yes |
| **Downloads** | [**Get Edge**](#aeremos-edge-recommended) | [Get AeremOS](#aeremos-bookworm) |
 
> ⚠️ **WARNING:** Use these images at your own risk. They have been tested and confirmed working on the author's own hardware, but there is no guarantee they will work the same way on every device or revision. Flashing custom firmware can brick your miner — proceed with caution, and always keep a backup of your original image if possible.
>
> **Do NOT attempt to update the kernel on these images.**
 
## Support
 
Need help, have questions, or want to chat with other users? Join the Discord:
 
[![Discord](https://img.shields.io/badge/Discord-Join%20Us-5865F2?logo=discord&logoColor=white)](https://discord.gg/j9URuAuuCK)
 
---
 
## AeremOS Edge (Recommended)
 
Debian 13 (Trixie), kernel 7.3.10.
 
| Miner | SoC | Boot Method | Image Download | Loader File | Tutorial | Notes |
|---|---|---|---|---|---|---|
| Bobcat G280 | PX30 | SD Card / Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Bobcat-280_trixie_edge_7.3.10_minimal.img.xz) | — | [SD](#sd-card-boot-instructions) / [SD to eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf) | Boots from SD ([Optional install to eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf)) |
| Bobcat G285 | RK3566 | SD Card / Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Bobcat-285_trixie_edge_7.3.10_minimal.img.xz) | — | [SD](#sd-card-boot-instructions) / [SD to eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf) | Boots from SD ([Optional install to eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf)) |
| Bobcat G29x | RK3566 | Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Bobcat-29x_trixie_edge_7.3.10_minimal.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [290](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G290-Flashing.md) / [295](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G295-Flashing.md) | |
| Panther X2/MerryIOT | RK3566 | SD Card / Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Panther-x2_trixie_edge_7.3.10_minimal.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [SD](#sd-card-boot-instructions) / [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Pantherx2-MerryIOT-Flashing.md) | Same image for SD and eMMC. Loader is only needed for USB eMMC flashing |
| Linxdot LD1001 | RK3566 | Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Linxdot-rk_trixie_edge_7.3.10_minimal.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Linxdot-LD1001-Flashing.md) | Board specific, see tutorial |
| Nebra RockPi (4B) | RK3399 | SD Card / Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Rockpi-4b_trixie_current_7.3.10_minimal.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3399_loader_v1.27.126.bin) | [SD](#sd-card-boot-instructions) / [SD to eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf) / [USB eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Rockpi-Flashing.md) | Same image for SD and eMMC. Boot from SD first to install to eMMC. Loader is only needed for USB eMMC flashing |
| Heltec HT-M2808 | RK3328 | Internal eMMC | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Heltec-htm2808_trixie_edge_7.3.10_minimal.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3328_loader_ddr333_v1.16.250.bin) | [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Heltec-M2808-Flashing.md) | |
| Raspberry Pi 4B Gateways | BCM2711 | SD Card | [**Download**](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS_1.00_Rpi4b_trixie_edge_7.3.10_minimal.img.xz) | — | [SD](#sd-card-boot-instructions) | Pi 4B only. For other Pi models, use [AeremOS](#aeremos-bookworm) |
 
> **Note:** When following a tutorial, use the image from the table above, even if the tutorial names a different file.
 
### Install from SD Card to eMMC
 
Applies to: **Bobcat G280, Bobcat G285, Nebra RockPi**
 
1. Boot Edge from the SD card.
2. Run `sudo aeremos-config` and follow the [eMMC Install Guide (PDF)](https://github.com/aeremio/aeremOS/blob/main/instructions/aeremOS-eMMC-Install-Guide.pdf).
3. Shut down, remove the SD card, then power the device back on.
 
> ⚠️ **This erases everything on the eMMC.** Use `aeremos-config`, not the older `*-sd2emmc.sh` scripts. Those were written for AeremOS (Bookworm) and don't update the Edge boot config, so the eMMC copy won't boot.
 
---
 
## AeremOS (Bookworm)
 
Debian 12 (Bookworm), kernel 6.18.
 
> 💡 **[AeremOS Edge](#aeremos-edge-recommended) is recommended instead.** Use these images only if Edge doesn't work on your device, or your Raspberry Pi isn't a 4B.
 
<details>
<summary><b>Show AeremOS (Bookworm) downloads</b></summary>
 
<br>
 
| Miner | SoC | Boot Method | Image Download | Loader File | Tutorial | Notes |
|---|---|---|---|---|---|---|
| Bobcat G280 | PX30 | SD Card | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat280.img.xz) | — | [SD](#sd-card-boot-instructions) | |
| Bobcat G285 | RK3566 | SD Card | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat285.img.xz) | — | [SD](#sd-card-boot-instructions) | |
| Bobcat G29x | RK3566 | Internal eMMC | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Bobcat29x.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [290](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G290-Flashing.md) / [295](https://github.com/aeremio/aeremOS/blob/main/instructions/Bobcat-G295-Flashing.md) | |
| Panther X2/MerryIOT | RK3566 | SD Card / Internal eMMC | [SD](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Pantherx2-SD.img.xz) / [eMMC](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Pantherx2.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [SD](https://github.com/aeremio/aeremOS/blob/main/instructions/PantherX2-MerryIOT-EMMC-Install.md) / [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Pantherx2-MerryIOT-Flashing.md) | Loader is only needed for USB eMMC flashing. SD tutorial covers cloning SD to eMMC |
| Linxdot LD1001 | RK3566 | Internal eMMC | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-LinxdotLD1001.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk356x_spl_loader_ddr1056_v1.10.111.bin) | [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Linxdot-LD1001-Flashing.md) | Board specific, see tutorial |
| Nebra RockPi (4B) | RK3399 | SD Card / Internal eMMC | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3399_loader_v1.27.126.bin) | [SD](#sd-card-boot-instructions) / [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Rockpi-Flashing.md) | Loader is only needed for USB eMMC flashing |
| Heltec HT-M2808 | RK3328 | Internal eMMC | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Heltec.img.xz) | [Loader](https://github.com/aeremio/aeremOS/blob/main/loader-files/rk3328_loader_ddr333_v1.16.250.bin) | [eMMC](https://github.com/aeremio/aeremOS/blob/main/instructions/Heltec-M2808-Flashing.md) | |
| Raspberry Pi Gateways | BCM27xx | SD Card | [Download](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-RaspiOS.img.xz) | — | [SD](#sd-card-boot-instructions) | RaspiOS-based image |
 
</details>
 
---
 
Everything below applies to both versions.
 
## Requirements
 
- Host PC running Linux, macOS, or Windows
- microSD card for SD-boot devices: **32GB minimum, High Endurance, 80 MB/s+ write speed** (smaller or slower cards may fail to boot or wear out quickly under Docker/database writes)
- USB data cable that fits your miner's flashing port, for eMMC flashing (see your device's tutorial)
- [balenaEtcher](https://etcher.balena.io/) or `dd` for writing SD images
- [RKDeveloptool](https://github.com/rockchip-linux/rkdeveloptool) (Linux/macOS) or RKDevTool.exe (Windows) for eMMC flashing
- Internet connection on the miner (required for Aerem-node to pull its Docker image)
 
## SD Card Boot Instructions
 
Applies to: **Bobcat G280, Bobcat G285, Panther X2, Nebra RockPi, Raspberry Pi Gateways**
 
1. Download the image for your device from the [AeremOS Edge table](#aeremos-edge-recommended).
2. Decompress the image:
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
6. Insert the SD card into the miner and power it on. The device should boot from the SD card, then pull and start Aerem-node automatically (allow a few minutes).
 
## eMMC Flashing Instructions (Bobcat G29x)
 
These steps are for the Bobcat G29x. For other devices, follow the tutorial linked in the download table.
 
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
 
Decompress the image first, then write it:
 
```bash
xz -d <imagename>.img.xz
sudo rkdeveloptool wl 0 <imagename>.img
```
 
### 6. Reset and Boot
 
```bash
sudo rkdeveloptool rd
```
 
Disconnect the USB cable and power-cycle the miner normally. It should boot from the internal eMMC, then pull and start Aerem-node automatically (allow a few minutes).
 
## First Boot
 
### Default Credentials
 
All images ship with the following default SSH login:
 
| Field    | Value  |
|----------|--------|
| Username | `root` |
| Password | `1234` |
 
> **Security Note:** Change the default password immediately after first boot with `passwd`.
 
### Aerem-node Auto-Start
 
On first boot, AeremOS automatically pulls the latest **Aerem-node** Docker image and starts the container — no manual setup required.
 
> ⏳ **First boot takes a few minutes.** The image has to download before Aerem-node starts. Leave the device powered on and connected to the internet until the container is up.
 
Check on it over SSH:
 
```bash
docker ps              # confirm the Aerem-node container is running
docker logs -f aerem   # follow its logs
```
 
## Troubleshooting
 
| Issue | Possible Cause | Fix |
|---|---|---|
| Device not detected by `rkdeveloptool ld` | Not in maskrom mode | Retry the button/timing sequence for your device |
| SD card not booting | Card not written correctly, or SD boot fused off | Re-write the image; confirm your device lists SD Card as a boot method in the tables above |
| Flash fails partway through eMMC write | Bad USB cable or port | Use a rated USB data cable and a direct (non-hub) USB port |
| Aerem-node not running after boot | Image still downloading, or no internet | Wait a few minutes, confirm network connectivity, then check `docker ps` |
| Edge doesn't boot or work on your device | Hardware or revision difference | Report it on [Discord](https://discord.gg/j9URuAuuCK), then try the [AeremOS](#aeremos-bookworm) image |
 
