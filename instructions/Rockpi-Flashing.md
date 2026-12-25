# ROCK Pi 4B: Custom OS Flashing Guide

Flash a raw OS image to the soldered eMMC of a ROCK Pi 4B over USB, using Maskrom mode.

## Characteristics

| | |
|---|---|
| SoC | Rockchip RK3399 |
| Flash target | eMMC, soldered to the board |
| SPI NOR flash | Present on ROCK Pi 4B; absent on the latest 4B+ |
| Flashing port | Upper USB 3.0 Type-A port (OTG) |
| Power | USB-C |
| Maskrom USB ID | `2207:330c` |

## Read Before Flashing

- **Try the SD card first.** Write the AeremOS image to a microSD card and boot from it. You may not need USB flashing at all.
- **Check your board.** This guide covers boards with soldered eMMC. If yours has a removable eMMC module, the Maskrom steps differ.

> **WARNING:** Flashing erases the existing OS, settings and user data on the eMMC. Back up anything you need first.

> **WARNING:** Use only RK3399 loaders and images built for the ROCK Pi 4B. RK3566 (`rk356x_*`) loaders and images will not work on this board.

## What You Need

- USB-A to USB-A **data** cable. USB-C to USB-A cables don't work with every PC.
- USB-C power supply for the board
- Female-to-female jumper wire
- An AeremOS image (see [Download AeremOS](#download-aeremos))
- The RK3399 loader: [rk3399_loader_v1.27.126.bin](https://dl.radxa.com/rockpi/images/loader/rk3399_loader_v1.27.126.bin)

### Install the Flashing Tool

**Windows**

1. Extract [DriverAssistant v5.14](https://dl.radxa.com/tools/windows/DriverAssitant_v5.14.zip), run `DriverInstall.exe` and click **Install Driver**. If an older version is installed, uninstall it first.
2. Extract [RKDevTool v2.96](https://dl.radxa.com/tools/windows/RKDevTool_Release_v2.96_zh.zip).

**Linux (Debian/Ubuntu)**

```bash
sudo apt-get update
sudo apt-get install -y libudev-dev libusb-1.0-0-dev dh-autoreconf pkg-config build-essential git wget
git clone https://github.com/rockchip-linux/rkdeveloptool
cd rkdeveloptool
autoreconf -i
./configure
make -j"$(nproc)"
sudo cp rkdeveloptool /usr/local/sbin/
```

**macOS:** follow [Radxa's macOS instructions](https://docs.radxa.com/en/rock4/rock4ab-se/low-level-dev/maskrom/macos).

## Download AeremOS

Pick one image. Allow about 7 GB of free disk space for the download and the extracted file.

| Version | Download | Extracted image |
|---|---|---|
| AeremOS 1.0 | [aeremOS-Rockpi.img.xz](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi.img.xz) | `aeremOS-Rockpi.img` |
| AeremOS-Edge | [aeremOS-Rockpi-Edge.img.xz](https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS-Rockpi-Edge.img.xz) | `aeremOS-Rockpi-Edge.img` |

**Linux/macOS: AeremOS**

```bash
curl -LO https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi.img.xz
xz -dk aeremOS-Rockpi.img.xz
```

**Linux/macOS: AeremOS-Edge**

```bash
curl -LO https://github.com/aeremio/aeremOS/releases/download/edge/aeremOS-Rockpi-Edge.img.xz
xz -dk aeremOS-Rockpi-Edge.img.xz
```

**Windows:** download the file and extract the `.img` with 7-Zip.

## Enter Maskrom Mode

The board enters Maskrom mode when it finds nothing bootable. Shorting the SPI clock to ground hides the SPI flash at power-on. Holding the Maskrom button at power-on disables the soldered eMMC.

### Locate the Maskrom Button

Boards with soldered eMMC have three small buttons, numbered on Radxa's diagram as 1 Reset, 2 Maskrom and 3 Recovery. You need **Maskrom**.

<img width="886" height="968" alt="Rockpi4bplus_key" src="https://github.com/user-attachments/assets/970d6e0d-095a-487e-9555-3dedaaa466d1" />


### Locate Pins 23 and 25

| Pin | Signal |
|---|---|
| 23 | SPI1_CLK |
| 25 | GND |

Hold the board with the USB/Ethernet ports facing down and the 40-pin header along the right edge:

- Odd pins (1–39) are the inner column, toward the center of the board. Pin 1 is at the top.
- Pin 23 is the 12th pin down in that column.
- Pin 25 is the 13th, directly below it.

Confirm pin 1 against the board's silkscreen before shorting anything.

> **WARNING:** Pin 17, in the same column, is 3.3V. Shorting the wrong pins can damage the board. Fit the jumper with the power off.

<img width="1000" height="1333" alt="Spi_clk_gnd" src="https://github.com/user-attachments/assets/a856dc44-4e2c-4e29-915f-b5aa75d922d1" />

### Steps

1. Unplug power and all cables.
2. Remove the microSD card.
3. Fit the jumper between pins 23 and 25. Skip this if your board has no SPI flash.
4. Connect the USB-A to USB-A cable from your PC to the **upper USB 3.0 port**. If your board has an OTG host/device switch, set it to device.
5. Press and hold the **Maskrom** button.
6. Connect USB-C power while still holding it.
7. Release the Maskrom button.
8. Check that the PC sees the board:
   - **Linux/macOS:** `sudo rkdeveloptool ld`
   - **Windows:** RKDevTool shows "Found One MASKROM Device"
9. Remove the jumper.

Expected `ld` output (`LocationID` will vary):

```
DevNo=1  Vid=0x2207,Pid=0x330c,LocationID=104  Maskrom
```

## Flash From Linux/macOS

1. Load the eMMC loader:

   ```bash
   sudo rkdeveloptool db /path/to/rk3399_loader_v1.27.126.bin
   ```

2. Test the connection. The expected output is `Test Device OK.`

   ```bash
   sudo rkdeveloptool td
   ```

3. *Optional:* clear the start of the eMMC to remove the old bootloader and partition table:

   ```bash
   dd if=/dev/zero of=./zero.img bs=1M count=64
   sudo rkdeveloptool wl 0 zero.img
   ```

4. Flash **one** of the images. This takes a while; do not interrupt it.

   **Flashing AeremOS**

   ```bash
   sudo rkdeveloptool wl 0 aeremOS-Rockpi.img
   ```

   **Flashing AeremOS-Edge**

   ```bash
   sudo rkdeveloptool wl 0 aeremOS-Rockpi-Edge.img
   ```

5. Reboot:

   ```bash
   sudo rkdeveloptool rd
   ```

6. Disconnect the USB-A cable. The board should boot AeremOS.

## Flash From Windows

1. Run `RKDevTool.exe` and confirm it reads "Found One MASKROM Device."
2. *Optional:* erase the eMMC:
   1. Open the **Advanced Function** tab.
   2. Select `rk3399_loader_v1.27.126.bin` next to **Boot** and click **Download**.
   3. Click **ReadCapability** to see the current storage.
   4. Click **Switch Storage** and choose **EMMC**.
   5. Click **EraseAll** and wait for it to finish.
   6. Re-enter Maskrom mode before continuing.
3. Open the **Download Image** tab.
4. In the **Loader** row, check the box and select `rk3399_loader_v1.27.126.bin`.
5. In the image row, check the box and set:
   - **Storage:** `EMMC`
   - **Address:** `0x00000000`
   - **Path:** `aeremOS-Rockpi.img` for AeremOS, or `aeremOS-Rockpi-Edge.img` for AeremOS-Edge
6. Check **Write by Address**.
7. Click **Run** and wait for completion. Do not interrupt it.
8. Disconnect the USB-A cable and power-cycle the board if it doesn't restart by itself. It should boot AeremOS.

## Troubleshooting

### Device not detected

- Use the **upper** USB 3.0 port on the board.
- Try another USB-A to USB-A data cable and another PC port.
- Make sure no microSD card is inserted.
- Confirm the board has power.
- Set the OTG switch, if present, to device.

### Board boots an OS instead of entering Maskrom

- Check that the jumper is on pins 23 and 25 **before** power is applied.
- Hold the Maskrom button **before** connecting power, and release it only after the board is powered.
- Make sure you're pressing Maskrom, not Reset or Recovery.

### `creating comm object failed`

Run `rkdeveloptool` with `sudo` or as root.

### `rkdeveloptool db` hangs or fails

- Confirm you're using an RK3399 loader, not an `rk356x` one.
- Re-enter Maskrom mode and try again.
- Try a different USB cable or port.

### `wl` fails after `db` succeeds

- Re-enter Maskrom mode, then run `db` and `wl` again.
- Make sure you loaded `rk3399_loader_v1.27.126.bin`.

### Flashing succeeded but the OS won't boot

- Make sure the image was fully extracted before flashing.
- Confirm it's a raw image that includes a bootloader. Radxa images ending in `-rkupdate.img` can't be flashed this way.
- Make sure the jumper and microSD card are removed.
- Read the boot log over UART, as described below.

## UART Debugging

The debug UART (UART2) is on pins 6, 8 and 10 of the 40-pin header. Use a **3.3V** USB-to-TTL serial adapter and cross the TX and RX lines. Leave the adapter's VCC pin unconnected.

| Board pin | Signal | Adapter pin |
|---|---|---|
| 6 | GND | GND |
| 8 | UART2 TXD | RXD |
| 10 | UART2 RXD | TXD |

Open the port at **1500000 8N1** (replace `/dev/ttyUSB0` with your adapter's port):

```bash
sudo picocom -b 1500000 /dev/ttyUSB0
```

If you get no output or garbled text:

- Swap RXD and TXD.
- Try an adapter that supports 1500000 baud. Many cheap ones don't.
