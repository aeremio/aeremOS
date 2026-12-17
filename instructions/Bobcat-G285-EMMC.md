# Bobcat 285 — Clone SD Card to eMMC

This guide walks through cloning a running SD card install to the onboard eMMC on a Bobcat 285, so the board can boot without the SD card.

## Requirements

- Bobcat 285 with a bootable SD card already running
- Internet access on the board (the script downloads a U-Boot image and any missing packages)
- eMMC with enough room for the used space on the SD card's rootfs (it can be smaller than the SD card itself)
- The eMMC's existing first-stage loader (idbloader) still intact. The script does not write one, so an eMMC that has been fully wiped won't boot from this alone

> **Warning:** this erases the partitions on the eMMC, including the stock firmware. Back it up first if you may want it back.

## 1. Boot from the SD card

Boot the Bobcat 285 from the SD card as usual.

## 2. SSH into the unit

```bash
ssh root@<board-ip>
```

## 3. Download the clone script

```bash
wget https://raw.githubusercontent.com/aeremio/aeremOS/refs/heads/main/scripts/bobcat285-sd2emmc.sh
```

## 4. Make it executable

```bash
chmod +x bobcat285-sd2emmc.sh
```

## 5. Run the script

Run it as root:

```bash
./bobcat285-sd2emmc.sh
```

The script will:

1. Read the partition layout from the SD card (`/dev/mmcblk0`).
2. Install any missing tools via `apt`.
3. Verify you're booted from the SD card, that the eMMC (`/dev/mmcblk1`) is present and unmounted, and that the rootfs will fit.
4. Download the custom `uboot.img` and check that it fits in the U-Boot partition.
5. Prompt for confirmation before touching the eMMC:

   ```
   This will ERASE /dev/mmcblk1. Type 'yes' to continue:
   ```

   Type **`yes`** and press Enter to proceed.

6. Repartition the eMMC, flash U-Boot, copy the boot partition, then format the rootfs partition and `rsync` the rootfs over.
7. Update `fstab` on the eMMC to match the new rootfs.
8. Update `boot.cmd` on the eMMC to boot from the eMMC, and rebuild `boot.scr`. The original is kept as `boot.cmd.sdcard.bak`.

Wait for the script to finish. It ends with:

```
Done.
This SoC's boot ROM may still prefer SD over eMMC (as with many Rockchip boards).
Pull the SD card and power-cycle to actually test eMMC boot.
```

## 6. Boot from eMMC

Power off the board, **remove the SD card**, then power it back on.

Once it's up, confirm it's running from the eMMC:

```bash
findmnt -n -o SOURCE /
```

This should print `/dev/mmcblk1p3`.

## eMMC partition layout

| Partition | Name | Contents | Size |
|---|---|---|---|
| p1 | `uboot` | Custom `uboot.img` (raw) | Same as SD card (4 MB) |
| p2 | `skyboot` | Boot files (vfat) | Same as SD card (512 MB) |
| p3 | `update` | Rootfs (ext4) | Remaining eMMC space |

## Troubleshooting

| Symptom | Cause |
|---|---|
| `Must run as root` | Log in as `root`, or run the script with `sudo` |
| `ERROR: no partition named '...' found on /dev/mmcblk0` | SD card doesn't use the expected layout, `/dev/mmcblk0` isn't the SD card |
| `ERROR: root (...) doesn't match expected SRC` | Not booted from the SD card, or device names differ from `/dev/mmcblk0` |
| `ERROR: /dev/mmcblk1 not found` | eMMC not detected, or device name differs — check `lsblk` |
| `ERROR: /dev/mmcblk1 has mounted partitions` | Unmount the eMMC partitions and run the script again |
| `ERROR: rootfs uses ~XMB, only YMB available` | SD card rootfs usage exceeds available eMMC space — free up space on `/` first |
| `curl` error during the U-Boot download | No internet access, or GitHub is unreachable. The eMMC hasn't been touched at this point |
| `WARNING: ... boot.cmd not found` | `boot.scr` was not updated, so the eMMC copy still points at the SD card and won't boot on its own |
