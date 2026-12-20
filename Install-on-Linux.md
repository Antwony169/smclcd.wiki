# Install on Linux

The ready-made driver is for Ubuntu 24.04 (amd64), whose LCDproc is version 0.5.9. For other systems, see
[Building from source](Building-from-source).

Run these as root:

```sh
apt install lcdproc
curl -L https://github.com/Antwony169/smclcd/archive/refs/tags/v2.0.1.tar.gz | tar xz
cd smclcd-2.0.1

install -m 644 prebuilt/linux-amd64/smclcd.so /usr/lib/x86_64-linux-gnu/lcdproc/smclcd.so
install -m 644 linux/udev/60-smclcd.rules /etc/udev/rules.d/
udevadm control --reload
udevadm trigger --subsystem-match=usb --attr-match=idVendor=15d9
```

In `/etc/LCDd.conf`, set the driver in the `[server]` section and add a section for it. The second section can stay
empty; [Settings](Settings) lists what can go in it.

```ini
[server]
Driver=smclcd

[smclcd]
```

Then start LCDd, now and at every boot:

```sh
systemctl enable lcdproc
systemctl restart lcdproc
```

**Why the udev rule is needed:** LCDd opens the panel as root and then runs as `nobody`. The rule gives `nobody`
access to this one USB device, so that LCDd can open it again after it was unplugged. If your LCDd runs as another
user (`User=` in `LCDd.conf`), change `OWNER` in the rule.

## Remove it

Choose another driver in `/etc/LCDd.conf`, then:

```sh
rm /usr/lib/x86_64-linux-gnu/lcdproc/smclcd.so /etc/udev/rules.d/60-smclcd.rules
udevadm control --reload
systemctl restart lcdproc
```
