# Install on pfSense

Tested on pfSense CE 2.7.2 with a panel, and on CE 2.9.2 (installer and driver; no panel there yet).

## 1. Packages

In **System > Package Manager**, install **LCDproc** and **System Patches**.

## 2. Run the installer

Run these as root, from a shell (option 8 on the console, or SSH):

```sh
mkdir -m 700 /tmp/smclcd-2.0.2 && cd /tmp/smclcd-2.0.2
fetch https://github.com/Antwony169/smclcd/releases/download/v2.0.2/smclcd-pfsense-2.0.2.tar.gz
sha256 -c 5f06062091acc057bda0e0f30cee1e6af2f8f30b2d9f538391810d85062c2c7e smclcd-pfsense-2.0.2.tar.gz
tar xzf smclcd-pfsense-2.0.2.tar.gz
sh smclcd-pfsense-2.0.2/install.sh
```

- **The folder:** only root can use it, so nobody else on the firewall can change the files between the download
  and the install. If `mkdir` says the folder exists, someone made it before you: remove it or choose another name.
- **The hash:** `sha256 -c` must not say `[ Failed ]`. The same hash is on the
  [release page](https://github.com/Antwony169/smclcd/releases/tag/v2.0.2). It proves the file is the one published
  here.
- **The installer** copies the bundle into a private folder, checks every file against its list of checksums, and
  then:
  1. installs the driver as `/usr/local/lib/lcdproc/smclcd.so` (a different one already there is kept in
     `/root/smclcd-backup/`);
  2. installs the hot-plug helper and its devd rule, and prepares a panel that is already plugged in;
  3. installs the firmware tools for the [panel firmware](Panel-firmware) (root only; nothing is written to the
     panel);
  4. adds the driver to the LCDproc page through System Patches (Auto Apply on);
  5. stops LCDproc while the driver changes and starts it again if it was running.

  An install that is already up to date is left alone. `--dry-run` shows what it would change and changes nothing.
  Each run writes a log in a new folder `/tmp/smclcd-install.XXXXXX/` (only root can read it); the path is printed at
  the start and the end.

**Why the helper is needed:** LCDd opens the panel as root and then runs as `nobody`. When the panel is plugged in,
the helper gives `nobody` access to that one USB device and releases it from FreeBSD's own driver. It touches no
other device. It logs to the system log (tag `smclcd`) and to `/var/log/smclcd-attach.log`.

## 3. Turn it on

In **Services > LCDproc**:

| Setting | Value |
|---|---|
| Enable | ticked |
| COM port | USB, auto-detected by the driver (smclcd) |
| Display size | 2 rows 16 columns |
| Driver | smclcd |

Save. Choose what to show on the **Screens** tab.

## After an update

- **LCDproc package updated:** click **Apply** for the patch in **System > Patches**. Auto Apply also does it at the
  next boot.
- **pfSense upgraded:** run the installer again. It puts back whatever the upgrade removed and leaves the rest.

## Remove it

Choose another driver or disable LCDproc in **Services > LCDproc**, then run the installer with `--uninstall` (from the
folder above, or a new download):

```sh
sh smclcd-pfsense-2.0.2/install.sh --uninstall
```

It reverts and deletes the patch and removes the driver, the helper, its devd rule and the firmware tools. Firmware
backups in `/root/smclcd-firmware-backups/` are kept.

## Install by hand

Without the installer, from the source of this release:

```sh
fetch -o - https://github.com/Antwony169/smclcd/archive/refs/tags/v2.0.2.tar.gz | tar xzf -
cd smclcd-2.0.2

install -m 755 prebuilt/freebsd-amd64/smclcd.so /usr/local/lib/lcdproc/smclcd.so

install -d -m 755 /usr/local/etc/devd
install -m 644 pfsense/devd/smclcd.conf /usr/local/etc/devd/
install -m 755 pfsense/devd/smclcd-attach /usr/local/libexec/
service devd restart
```

If the panel is already plugged in, unplug it and plug it in again, or run the helper once for it:

```sh
usbconfig | grep -iE 'SuperMicro LCD|0x15d9'     # shows the panel as ugenB.D, for example ugen0.2
/usr/local/libexec/smclcd-attach ugen0.2
```

`smclcd-attach --dry-run ugen0.2` shows what it would do.

Then add the driver to the LCDproc page:

1. In **System > Patches**, click **Add New Patch**.
2. Paste the contents of
   [pfSense-pkg-LCDproc-smclcd.diff](https://github.com/Antwony169/smclcd/blob/v2.0.2/pfsense/System_Patches/pfSense-pkg-LCDproc-smclcd.diff).
3. Set **Path Strip Count** to `1` and **Base Directory** to `/`, and tick **Auto Apply**.
4. Save, then click **Apply** next to the patch.

It fits LCDproc package 0.12_1 (pfSense CE 2.7.2) and 0.12.4 (CE 2.9.x). Then turn it on as in step 3.

To remove a manual install: choose another driver or disable LCDproc, revert and delete the patch in
**System > Patches**, then:

```sh
rm /usr/local/lib/lcdproc/smclcd.so /usr/local/etc/devd/smclcd.conf /usr/local/libexec/smclcd-attach
service devd restart
```
