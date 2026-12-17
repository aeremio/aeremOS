# Bobcat 280 — Clone SD Card to eMMC

This guide walks through cloning a running SD card install to the onboard eMMC on a Bobcat 280 (PX30), so the board can boot without the SD card.

## Requirements

- Bobcat 280 with a bootable SD card already running (GPT, with a boot partition and a rootfs partition)
- Network access to the board, plus internet access on the board if any required packages are missing
- eMMC with enough room for the used space on the SD card's rootfs (it can be smaller than the SD card itself)

> **Warning:** this erases the eMMC, including the factory U-Boot and the stock `boot`, `update` and `rootfs` partitions. Back it up first if you may want the stock firmware back.

## 1. Boot from the SD card

Boot the Bobcat 280 from the SD card as usual.

## 2. SSH into the unit

```bash
ssh root@<board-ip>
```

## 3. Download the clone script

```bash
wget https://raw.githubusercontent.com/aeremio/aeremOS/refs/heads/main/scripts/bobcat280-sd2emmc.sh
```

## 4. Make it executable

```bash
chmod +x bobcat280-sd2emmc.sh
```

## 5. Run the script

Run it as root:

```bash
./bobcat280-sd2emmc.sh
```

The script will:

1. Install any missing tools via `apt`.
2. Verify you're booted from the SD card (`/dev/mmcblk0`), that the eMMC (`/dev/mmcblk2`) is present and unmounted, and that the SD card uses GPT.
3. Check that the rootfs will fit on the eMMC.
4. Prompt for confirmation before touching the eMMC:

   ```
   This will ERASE /dev/mmcblk2 (including its 'boot', 'update', and 'rootfs' partitions).
   Type 'yes' to continue:
   ```

   Type **`yes`** and press Enter to proceed.

5. Copy the idbloader/U-Boot area from the SD card, replacing the factory U-Boot, which can't boot this image.
6. Repartition the eMMC, format the boot and rootfs partitions, and `rsync` both filesystems over.
7. Update `extlinux.conf` on the eMMC to use the eMMC rootfs (`root=/dev/mmcblk2p2`), and raise the kernel `loglevel` from 1 to 8 so boot messages are shown.

Wait for the script to finish. It ends with:

```
Done. Remove SD card and power-cycle to boot from eMMC.
```

## 6. Boot from eMMC

Power off the board, **remove the SD card**, then power it back on.

Once it's up, confirm it's running from the eMMC:

```bash
findmnt -n -o SOURCE /
```

This should print `/dev/mmcblk2p2`.

## eMMC partition layout

| Area | Name | Contents | Size |
|---|---|---|---|
| Before p1 | — | idbloader/U-Boot (raw, copied from SD card) | Same as SD card |
| p1 | `boot` | Boot files (vfat) | ~537 MB |
| p2 | `rootfs` | Rootfs (ext4) | Remaining eMMC space |

## Troubleshooting

| Symptom | Cause |
|---|---|
| `Must run as root` | Log in as `root`, or run the script with `sudo` |
| `ERROR: root (...) doesn't match expected SRC` | Not booted from the SD card, or device names differ from `/dev/mmcblk0` |
| `ERROR: /dev/mmcblk2 not found` | eMMC not detected, or device name differs — check `lsblk` |
| `ERROR: /dev/mmcblk2 has mounted partitions` | Unmount the eMMC partitions and run the script again |
| `ERROR: expected GPT on /dev/mmcblk0` | SD card doesn't use the expected GPT layout |
| `ERROR: rootfs uses ~XMB, only YMB available` | SD card rootfs usage exceeds available eMMC space — free up space on `/` first |
| `WARNING: ... extlinux.conf not found` | The root path was not updated, so eMMC boot will fail |
| Script stops after `--- resulting cmdline ---` | No `cmdline=` line in `extlinux.conf`. Check that the file has `root=/dev/mmcblk2p2` before rebooting |
