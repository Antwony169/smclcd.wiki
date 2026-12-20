# smclcd

`smclcd` makes the 2x16 USB LCD in some Supermicro servers work with
[LCDproc](https://github.com/lcdproc/lcdproc), on pfSense and on Linux. These pages describe version 2.0.1.

**Start here**

- [Install on pfSense](Install-on-pfSense)
- [Install on Linux](Install-on-Linux)
- [Settings](Settings): keys, key repeat, characters, brightness
- [Troubleshooting](Troubleshooting)

**Going further**

- [Panel firmware](Panel-firmware): optional replacement firmware with brightness levels and a clock
- [Building from source](Building-from-source): for systems without a ready-made driver
- [Testing and security](Testing-and-security): what was tested and reviewed, and where the code comes from

## Supported panels

All of these contain the same LCD, USB ID `15d9:1133`:

| Part number | Module | Chassis |
|---|---|---|
| MCP-210-00007-01, -02, -0V | 1U front bezel | SC813, SC815, SC819 |
| MCP-210-00033-01, -02 (OEM only) | front panel | SC512 |
| MCP-220-00095-0B | 5.25" drive bay tray | SC213, SC219, SC731, SC732, SC733, SC747, SC822, SC833, SC835, SC847 |

Tested with MCP-210-00007-01. The colour OLED module (MCP-220-00119-0B) is a different device and is not supported.

To check that yours is connected:

```sh
usbconfig | grep -iE 'SuperMicro LCD|0x15d9'    # FreeBSD, pfSense (as root)
lsusb -d 15d9:1133                              # Linux
```

## What works

- Text, bars, big digits, icons, the heartbeat, the cursor and the backlight
- All six keys, with auto-repeat
- Unplugging the panel and plugging it in again while LCDd runs
- The panel's original firmware; firmware 2.x adds brightness levels and an idle clock
