# Settings

These go in the `[smclcd]` section of `LCDd.conf`. All of them are optional. The panel is found by its USB ID and
its size is fixed, so there is no device or size to set.

| Setting | Default | What it does |
|---|---|---|
| `KeyMap_Up`, `KeyMap_Down`, `KeyMap_Left`, `KeyMap_Right`, `KeyMap_Enter` | the key's own name | the key name LCDd reports for each key |
| `KeyMap_Cancel` | `Escape` | the same, for the Cancel key |
| `KeyRepeatDelay` | 500 | milliseconds until a held key repeats (0 to 3000; 0 turns repeat off) |
| `KeyRepeatInterval` | 300 | milliseconds between repeats (0 to 3000; 0 turns repeat off) |
| `CharMap` | `hd44780_default` | character set of the panel, see below |
| `Brightness` | 1000 | backlight level when on, 0 to 1000 |
| `OffBrightness` | 0 | backlight level when LCDd turns it "off"; above 0 it dims instead |

`Brightness` and `OffBrightness` need [panel firmware](Panel-firmware) 2.x. With the original firmware, the
backlight is only on or off.

Example: dim the backlight to 10% instead of switching it off.

```ini
[smclcd]
Brightness=800
OffBrightness=100
```

**CharMap:** the panels seen so far have the Japanese character ROM (A00), which is the default. If accented letters
look wrong, try `hd44780_euro`. For Cyrillic ROMs there are `hd44780_koi8_r`, `hd44780_cp1251` and
`hd44780_8859_5`. If the name is unknown, LCDd logs the list of valid ones and uses the default.

**On pfSense,** the LCDproc package writes `LCDd.conf` itself, and its page has no fields for these settings yet, so
the defaults apply.
