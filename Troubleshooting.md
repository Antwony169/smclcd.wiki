# Troubleshooting

## The panel stays blank or shows nothing new

1. **Is it connected?** `usbconfig | grep -iE 'SuperMicro LCD|0x15d9'` (pfSense) or `lsusb -d 15d9:1133` (Linux).
2. **Is LCDd running?** `pgrep -l LCDd`
3. **What does the driver say?** Ask LCDd for its status line:

   ```sh
   printf 'hello\ninfo\nbye\n' | nc -w 3 localhost 13666
   ```

   It shows whether the panel is connected, its firmware, and counts of errors and reconnects.
4. **What is in the log?** `grep -i smclcd /var/log/system.log` (pfSense) or `journalctl -t LCDd` (Linux).

## Common causes

| What you see | Cause and fix |
|---|---|
| pfSense: LCDd does not start | The COM port is "None". Set it to "USB, auto-detected by the driver (smclcd)". |
| pfSense: no `smclcd` in the driver list | The patch is not applied. Check **System > Patches**. |
| It works until the panel is unplugged | The hot-plug helper (pfSense) or udev rule (Linux) is missing. The log says so and names the user LCDd runs as. |
| "cannot claim USB interface" | Another program has the panel, or the hot-plug helper has not run for it. Replug the panel. |
| Accented letters look wrong | Try another `CharMap`, see [Settings](Settings). |
| `Brightness` has no effect | The panel has its original firmware, see [Panel firmware](Panel-firmware). |
| The panel shows up as `03eb:2ffd` | It is in its bootloader: the PSEN jumper is fitted. Remove it and replug the panel. |
| "slow USB write" in the log | A bad hub, cable or port, weak power, or USB passthrough to a virtual machine. |

## Virtual machines

Give the panel to one virtual machine only. If it is listed but does not respond after being passed through, attach it
to the machine again or replug it.

## More detail in the log

On Linux, set `ReportLevel=4` in the `[server]` section of `LCDd.conf` to log the versions and where the panel was
found, or `5` for every USB packet.

## Reporting a problem

Open an [issue](https://github.com/Antwony169/smclcd/issues) with your system's version, the status line from step 3
and the log lines. Report security problems privately, through **Report a vulnerability** on the
[Security tab](https://github.com/Antwony169/smclcd/security).
