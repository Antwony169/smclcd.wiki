# Building from source

Only needed if there is no [ready-made driver](https://github.com/Antwony169/smclcd/tree/main/prebuilt) for your
system. pfSense has no compiler: build on FreeBSD and copy the file over.

You need a C compiler, autoconf, automake, pkg-config and libusb-1.0 (part of the base system on FreeBSD), and the
LCDproc 0.5.9 source, which is attached to the
[smclcd release](https://github.com/Antwony169/smclcd/releases/tag/v2.0.1)
(sha256 `d48a915496c96ff775b377d2222de3150ae5172bfb84a6ec9f9ceab962f97b83`).

## The driver

Unpack LCDproc next to this repository, with the repository in a directory named `smclcd`:

```sh
tar xzf lcdproc-0.5.9.tar.gz && cd lcdproc-0.5.9
for p in ../smclcd/lcdproc/0.5.9-fixes/patch-* ../smclcd/lcdproc/port-files/patch-smclcd-*; do
  patch -p0 < "$p"
done
cp ../smclcd/driver/smclcd.c ../smclcd/driver/smclcd.h server/drivers/
autoreconf -fi
./configure --enable-drivers=smclcd --enable-libusb-1-0 --disable-libusb
make
```

The driver is `server/drivers/smclcd.so`. The steps are the same on FreeBSD and Linux.

In the FreeBSD or pfSense `sysutils/lcdproc` port, the patches in `lcdproc/port-files/` go next to the port's own.
The port does not need the ones in `0.5.9-fixes/`.

## The flash helper

```sh
cc -O2 -Wall -Wextra -o smclcd-dfu tools/smclcd-dfu.c -lusb                                      # FreeBSD
cc -O2 -Wall -Wextra -o smclcd-dfu tools/smclcd-dfu.c $(pkg-config --cflags --libs libusb-1.0)  # Linux
```

## LCDproc's development version

`git apply lcdproc/master/lcdproc-master.patch` adds the driver, its build entries, its settings and its manual page
to LCDproc's git master. Then build it as usual.

## Running the tests

See [tests/](https://github.com/Antwony169/smclcd/tree/main/tests).
