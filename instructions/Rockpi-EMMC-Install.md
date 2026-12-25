# Rock Pi 4B — Install AeremOS to eMMC

> **Warning:** This erases everything on the eMMC.

> **Stock balena firmware only:** This flasher is for Rock Pi 4B units still running the stock balena firmware on the eMMC. If AeremOS is already on the eMMC, the SD card may not boot.

**Download:** [aeremOS-Rockpi-Flasher-Edge.img.xz](https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi-Flasher-Edge.img.xz)

1. **Flash the image to an SD card** with [balenaEtcher](https://etcher.balena.io/) (no need to extract the `.xz`), or [with `dd`](#flash-with-dd-linux).
2. **Insert the SD card** into the powered-off Rock Pi, then plug in the power.
3. **Let it sit.** The blue LED turns solid while it flashes the eMMC. Do not unplug the power.
4. **Wait up to 10 minutes**, until the blue LED flashes 3 times over and over again. That means it's done flashing your eMMC.
5. **Unplug the power and remove the SD card.**
6. **Plug the power back in** to boot AeremOS.

## Flash with dd (Linux)

Find your SD card with `lsblk`, then replace `/dev/sdX` with it. Use the whole disk (`/dev/sdX`), not a partition (`/dev/sdX1`). **This erases the disk you name, so double-check it.**

```bash
wget https://github.com/aeremio/aeremOS/releases/download/1.0/aeremOS-Rockpi-Flasher-Edge.img.xz
xz -dc aeremOS-Rockpi-Flasher-Edge.img.xz | sudo dd of=/dev/sdX bs=4M iflag=fullblock conv=fsync status=progress
```

## LED status

| Blue LED | Meaning |
|---|---|
| Solid | Flashing |
| 3 quick flashes, pause, repeat | Done |
| Slow, even blink | Failed. Power off, check the eMMC module is seated, and try again |

If the LED never turns solid, check that the unit still has the stock balena firmware, then reflash the SD card or try a different one.
