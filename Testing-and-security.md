# Testing and security

Only parts that have been tested and have passed a security review are published.

## What was tested

Version 2.0.2 adds the pfSense installer; the driver, the firmware tools and the panel firmware are the 2.0.1
builds.

- pfSense installer (2.0.2): unit tests (`tests/test-install.sh`, `tests/test-systempatches-log.sh`) under FreeBSD
  sh and dash; install, update, uninstall and a fresh install on pfSense CE 2.7.2 with the panel (LCDd opened it
  every time) and on CE 2.9.2; a bundle with one edited file is refused before anything changes; the download
  steps in [Install on pfSense](Install-on-pfSense) checked under the console's shell.

Version 2.0.1:

- Factory firmware 1.2 and firmware 2.x panels; FreeBSD 15 and Ubuntu 24.04 builds of the module (from the
  0.5.9 release with these patches); `lcdproc-master.patch` applied and built on LCDproc master (e827e66) on
  FreeBSD 15 and Ubuntu 24.04.
- pfSense CE 2.7.2 (LCDproc 0.12_1): patch applied with System Patches, LCDd running the driver, Save
  validation. LCDproc 0.12.4: the patch applies cleanly and the patched files pass `php -l`.
- pfSense CE 2.9.2 (LCDproc 0.12.4): LCDd runs with the prebuilt driver; not yet tried there with a panel.
- Hot-plug helper: unit tests (`tests/test-smclcd-attach.sh`, run without root: malformed device names,
  usage errors, dry run, the device-node change, the HID-driver detach) under FreeBSD sh, dash and bash; run
  on pfSense CE 2.7.2 with the panel (a physical replug: devd ran it and LCDd reconnected).
- Firmware 2.0.1: written to a panel with `smclcd-flash` (with the jumper) and read back; the hardware test with
  the driver (display, all keys, backlight, clock, replug) passed. Version 2.0.0, which differs only in its USB
  names, ran 15 minutes under load and 3 minutes idle without an error or an unexpected restart.
- Flash tools: backup, erase, write and verify on pfSense CE 2.7.2; unit tests on FreeBSD and Linux.
- Linux udev rule: LCDd running as `nobody` on Ubuntu 24.04 opens and reopens the panel.
- Unit tests, a fuzzer (libFuzzer with AddressSanitizer and UndefinedBehaviorSanitizer) over the USB input
  and the LCDd client calls, and hardware tests with the panel.

## Security review

Reviewed on 2026-12-19: the whole driver (every function; an hour of fuzzing on FreeBSD and on Linux, static
analysers, valgrind), the pfSense patch, the hot-plug helper (it runs as root) and rule, the Linux udev rule and
the LCDproc build patches. Reviewed on 2026-12-20: the panel firmware and the flash tools (both in full), and the
pfSense installer (in full). The installer review found one low-severity problem, fixed before release: if the
bundle's folder could not be written, the System Patches helper logged to a predictable file name in /tmp and
could be made to append to another file through a planted link. Its logs now go to a new folder only root can use.

Report security problems privately, through **Report a vulnerability** on the
[Security tab](https://github.com/Antwony169/smclcd/security), not in a public issue.

## Where the code comes from

The panel's interfaces (USB protocol, pin connections, commands) were learned by reverse engineering the
vendor's library and the module's original firmware, so that the panel can be used on systems the vendor's
software does not support. The driver and firmware are our own code: no Supermicro code is included, and neither
the vendor's software nor the original firmware is distributed here.

The USB protocol is described in [PROTOCOL.md](https://github.com/Antwony169/smclcd/blob/main/PROTOCOL.md).
