# Install on pfSense

Tested on pfSense CE 2.7.2 with a panel. On CE 2.9.2 the driver loads and runs, but it has not been tried there
with a panel yet.

## 1. Packages

In **System > Package Manager**, install **LCDproc** and **System Patches**.

## 2. Driver and hot-plug helper

Run these as root, from a shell (option 8 on the console, or SSH):

```sh
fetch -o - https://github.com/Antwony169/smclcd/archive/refs/tags/v2.0.1.tar.gz | tar xzf -
cd smclcd-2.0.1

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

**Why the helper is needed:** LCDd opens the panel as root and then runs as `nobody`. When the panel is plugged in,
the helper gives `nobody` access to that one USB device and releases it from FreeBSD's own driver. It touches no
other device. `smclcd-attach --dry-run ugen0.2` shows what it would do. It logs to the system log (tag `smclcd`)
and to `/var/log/smclcd-attach.log`.

## 3. Add the driver to the LCDproc page

1. In **System > Patches**, click **Add New Patch**.
2. Paste the contents of
   [pfSense-pkg-LCDproc-smclcd.diff](https://github.com/Antwony169/smclcd/blob/v2.0.1/pfsense/System_Patches/pfSense-pkg-LCDproc-smclcd.diff).
3. Set **Path Strip Count** to `1` and **Base Directory** to `/`, and tick **Auto Apply**.
4. Save, then click **Apply** next to the patch.

It fits LCDproc package 0.12_1 (pfSense CE 2.7.2) and 0.12.4 (CE 2.9.x).

## 4. Turn it on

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
- **pfSense upgraded:** check that `/usr/local/lib/lcdproc/smclcd.so` is still there, and repeat step 2 if not.

## Remove it

Choose another driver or disable LCDproc, revert the patch in **System > Patches**, then:

```sh
rm /usr/local/lib/lcdproc/smclcd.so /usr/local/etc/devd/smclcd.conf /usr/local/libexec/smclcd-attach
service devd restart
```
