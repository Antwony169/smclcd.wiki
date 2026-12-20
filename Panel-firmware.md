# Panel firmware

Optional. The driver works with the panel's original firmware. Replacing it adds:

- backlight levels (see [Settings](Settings));
- a big 24-hour clock while LCDd is not running. It appears once LCDd has set the time, and a key press brightens
  it for a few seconds;
- a watchdog that restarts the panel if it ever hangs.

## Before you start

- **The module has to be opened.** Updating needs the **PSEN** jumper on its circuit board. The same goes for every
  later update, and for going back.
- **Keep the backup.** `smclcd-flash` saves the panel's current firmware in `/root/smclcd-firmware-backups/` before it
  erases anything. Copy it somewhere safe: the original firmware cannot be downloaded here.
- **Only for this chip.** It is written for modules with the Atmel AT89C5130A (board FP-LCD-M1). The tool refuses any
  other chip.
- **At your own risk.** There is no warranty.

## Install the tools

On pfSense, the [installer](Install-on-pfSense) has already put them in place: `smclcd-flash`, its helper and the
firmware 2.0.1. On Linux, or after an install by hand, run these as root in the `smclcd-2.0.2` directory from the
installation:

```sh
install -d -m 755 /usr/local/libexec /usr/local/share/smclcd
install -m 700 tools/smclcd-flash.sh /usr/local/sbin/smclcd-flash
install -m 700 prebuilt/freebsd-amd64/smclcd-dfu /usr/local/libexec/smclcd-dfu    # pfSense
install -m 700 prebuilt/linux-amd64/smclcd-dfu /usr/local/libexec/smclcd-dfu      # or: Ubuntu
install -m 644 firmware/smclcd-fw-2.0.1.hex /usr/local/share/smclcd/firmware.hex
```

## Write the firmware

```sh
smclcd-flash status             # what the panel runs now
smclcd-flash --dry-run flash    # checks the panel and the image, changes nothing
smclcd-flash flash
```

`flash` stops LCDproc and then guides you:

1. When it says so, fit the PSEN jumper, then unplug the panel's USB cable and plug it in again. It waits up to 5
   minutes.
2. It saves the old firmware, writes the new one and reads it back to verify it.
3. When it says so, remove the jumper and replug the panel again. LCDproc is started again if it was running.

If it is interrupted, the panel stays in its bootloader and you can run it again. While the jumper is fitted, the
panel shows up as `03eb:2ffd` (Atmel) instead of `15d9:1133`. That is the chip's own bootloader.

## Go back to the original firmware

```sh
smclcd-flash restore
```

This writes back the first backup that was made of the original firmware. It also needs the jumper.

The source, and how to build it: [firmware/](https://github.com/Antwony169/smclcd/tree/main/firmware).
