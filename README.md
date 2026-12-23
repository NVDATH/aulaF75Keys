# AULA F75 key editor for NVDA

Edit the **Fn layer** (and optionally the base layer) of an **AULA F75** keyboard (USB `258a:010c`) from an
accessible NVDA dialog, **without the AULA software**, and keep the changes after unplugging the keyboard.

Searching for: *AULA F75 Fn layer remap resets after unplug*, *AULA F75 screen reader*, *AULA F75 NVDA*,
*258a:010c HID feature report keymap*. The answer is in [Protocol notes](#protocol-notes).

## Status: read this first

Tested by one person, on one keyboard. Treat everything below as "worked here", not as a guarantee.

- **Tested on:** one AULA F75, USB ID `258a:010c`, wired mode, Windows 11, NVDA 2026.3.2 (Python 3.13).
- **Worked:** reading the Fn layer; writing changed keys; the changes survive unplugging and work on the 2.4G
  dongle and over Bluetooth; modifier combinations such as Ctrl+Shift+Home; the Applications key; the dialog itself.
- **Included but not tested:** editing the base layer; media keys, keypad keys and F13-F24 as targets.
- **Not tested at all:** other AULA models, other F75 firmware versions, NVDA versions other than 2026.3.2.
- **Not covered:** macros, lighting, writing the keymap over the dongle or Bluetooth (writing only worked over the USB cable).

This tool writes to the keyboard's configuration. A backup of the layer is saved before every write, and the
keyboard can be factory reset (see [Recovery](#recovery)), but you use it at your own risk.

## Why this exists

The AULA configuration software does not work with a screen reader. A first attempt with a raw HID script changed
the keys immediately but **everything went back to normal after unplugging the keyboard**. Comparing the frame
that script sent with the frame the keyboard itself uses showed what was wrong (see
[Protocol notes](#protocol-notes)). The corrected frame persists, and this add-on wraps it in an NVDA dialog.

## Install

**As an add-on (recommended):**

- [Download aulaF75Keys-0.1.nvda-addon](https://raw.githubusercontent.com/NVDATH/aulaF75Keys/main/aulaF75Keys-0.1.nvda-addon
)

Open the downloaded `.nvda-addon` file while NVDA is running, confirm the installation, and restart NVDA.

**If you ever used the developer scratchpad copy** (`scratchpad\globalPlugins\aulaF75Keys.py`), delete that copy
first. Two copies of the same plugin would both load.

## Use

1. Connect the keyboard with the **USB cable**, set the switch on its side to **wired** mode, and close the AULA
   software if it is running. Configuration only works over the cable.
2. Open **NVDA menu > Tools > AULA F75 keys...** You can also assign a key to "Open the AULA F75 key editor" in
   NVDA's Input Gestures dialog (category "AULA F75").
3. The dialog reads the Fn layer from the keyboard. The controls are:
   - **Layer:** Fn layer (default) or Base layer.
   - **Keys:** every key with its current value, for example `Left: special function type 0x08 (08 04 02 00)`.
   - **Ctrl, Shift, Alt, Win** check boxes and a **Key** list (letters, digits, F1-F24, navigation keys, keypad,
     Application, and a group of media keys).
   - **Assign to key** puts your choice on the selected key as a *pending* change (shown as "pending, was ...").
     **Undo change** removes it. Nothing is written yet.
   - **Write to keyboard** asks for confirmation with a list of the changes, then writes and reads the layer back.
   - **Read from keyboard** reloads, **Restore backup...** writes a saved backup file, **Output** shows the log.
4. Backups are saved before every write in the `aulaF75Backups` folder of your NVDA configuration folder
   (normally `%APPDATA%\nvda\aulaF75Backups`) as `aula_f75_layer<layer>_<time>.bin`.

Things to know:

- F1-F12 are shown but cannot be edited (the aula-f75-linux notes say the firmware pins them).
- Media keys cannot be combined with Ctrl, Shift, Alt or Win.
- Keys that currently hold a firmware function (type `07`, `08`, `0D`, for example the Fn+arrow lighting keys)
  can be overwritten. The confirmation lists them as "replaces a special function".
- Only the keys you changed are touched. The add-on always reads the current layer first and keeps every other
  byte as it was.

## Recovery

- **Restore backup...** in the dialog (or `tools/aula_fn_write.py --restore`) writes a saved layer back.
- Hold **Fn+Esc for about 5 seconds** to factory reset the keyboard. This comes from the notes of the
  [aula-f75-linux](https://github.com/cloudglides/aula-f75-linux) project, whose author tested it on a real keyboard.

## Command line tools

Python 3 on Windows, no extra packages. Connect the cable and close the AULA software first.

- `tools/aula_read_only.py` reads both layers, prints every non-empty slot in readable form, and saves
  `aula_layer1_fn.bin` and `aula_layer0_base.bin`. It never writes to the keyboard. Running it again overwrites
  those two files.
- `tools/aula_fn_write.py` reads the current Fn layer, changes only the keys in the `EDITS` table at the top of
  the file, and writes it back. Run without arguments it only shows the plan. `--write` writes and reads back,
  `--restore file.bin` writes a backup file. It saves `aula_fn_backup_<time>.bin` before every write.

## Protocol notes

Everything is a HID **feature report of 520 bytes** on the keyboard interface whose `FeatureReportByteLength` is
520 (USB `258a:010c`, wired). On Windows the buffer starts with the report ID `0x06`.

**Read a layer.** SetFeature with `06 83 LL 00 01 00 00 02`, padded with zeros to 520 bytes, then GetFeature on
report `0x06`. `LL` is `00` for the base layer and `01` for the Fn layer. The reply is 520 bytes, echoes the
header, and ends with `5A A5` at offsets 518-519.

**Write a layer.** Take the data you read, change header bytes 0-7 to `06 03 LL 00 01 00 00 02`, change the slots
you want, keep everything else byte for byte (including the trailing `5A A5`), and send it with one SetFeature of
520 bytes. No checksum and no separate save command were needed. The keyboard stores it.

**Slots.** Key number `i` lives at byte offset `8 + 4*i`, 4 bytes long.

| Slot bytes | Meaning |
| --- | --- |
| `00 <mod> 00 <usage>` | keyboard key. `mod` bits: Ctrl `01`, Shift `02`, Alt `04`, Win `08` (right side: `10`, `20`, `40`, `80`). `usage` is the USB HID keyboard usage |
| `00 00 00 00` | no action |
| `02 00 <high> <low>` | media key, a 16-bit consumer usage (for example Mute is `02 00 00 E2`). Seen in several factory Fn+F-row slots (read-only there); writing it to other keys is untested |
| `07 ..`, `08 ..`, `0D ..` | firmware functions (lighting and similar). Meaning not known |

Usage examples: A-Z `04`-`1D`, 1-9 `1E`-`26`, 0 `27`, Enter `28`, Esc `29`, Tab `2B`, Space `2C`, F1-F12
`3A`-`45`, PrintScreen `46`, Insert `49`, Home `4A`, PageUp `4B`, Delete `4C`, End `4D`, PageDown `4E`,
Right `4F`, Left `50`, Down `51`, Up `52`, Application `65`.

Slot numbers for the 80 keys of the F75 layout:

```
 0 Esc       1 `         2 Tab       3 Caps      4 LShift    5 LCtrl
 7 1         8 Q         9 A        10 Z        11 Win      12 F1
13 2        14 W        15 S        16 X        17 LAlt     18 F2
19 3        20 E        21 D        22 C        24 F3       25 4
26 R        27 F        28 V        30 F4       31 5        32 T
33 G        34 B        35 Space    36 F5       37 6        38 Y
39 H        40 N        42 F6       43 7        44 U        45 J
46 M        48 F7       49 8        50 I        51 K        52 ,
53 RAlt     54 F8       55 9        56 O        57 L        58 .
59 Fn       60 F9       61 0        62 P        63 ;        64 /
66 F10      67 -        68 [        69 '        70 RShift   72 F11
73 =        74 ]        77 ←        78 F12      79 Bksp     80 \
81 Enter    82 ↑        83 ↓        85 Del      86 PgUp     87 PgDn
88 End      89 →
```

Slots 75, 76 and 84 also hold values on this unit but are not part of that list. Slot 59 is labelled Fn in this
table but reads `00 10 00 00` on the base layer (the right-Ctrl modifier bit), so that label may be wrong.

Defaults seen on the test unit's Fn layer: Fn+Left `08 04 02 00`, Fn+Right `08 04 01 00`, Fn+Up `08 03 01 00`,
Fn+Down `08 03 02 00`, Fn+`\` `08 00 00 00`, Fn+End `00 00 00 4A` (Home). F1-F12 on the Fn layer hold media
keys and a few shortcuts. These may differ on other units, so always read the real values before writing.

**What did not persist.** A first script sent a frame that took effect immediately but reverted after unplugging.
It differed from the keyboard's own frame in four ways: header `06 03 01 00 00 00 00 00` (bytes 4-7 zero), no
`5A A5` trailer, an extra checksum byte written at offset 8 (which is slot 0, the Esc key), and the key placed in
slot byte 2 instead of byte 3. All four were corrected at the same time, so **it is not known which one decides
whether the keyboard stores the layer.**

**Modifier chords and release order.** For a key assigned as a modifier plus a key, the firmware presses the
modifier a few milliseconds before the key and **releases the modifier 2-4 ms before the key** (measured with a
low-level keyboard hook on Windows 11). A program that looks at the modifier when the key is *released* will not see
it. Example: on Windows 11, Shift+Application set on the keyboard gave the new compact context menu in File
Explorer, while holding a real Shift key while pressing the Application key gave the classic menu. Shift+F10 also
gave the new menu on the test machine. Other users report different results, so test on your own system.

## Credits

- The protocol groundwork comes from the notes of [aula-f75-linux](https://github.com/cloudglides/aula-f75-linux)
  by cloudglides (MIT), which documents the F75 feature-report layout. The findings here were reported in
  [issue #6](https://github.com/cloudglides/aula-f75-linux/issues/6).
- Written with the help of AI assistants (Gemini, then Claude) and tested by the author on their own keyboard.
- Not affiliated with AULA. All names belong to their owners.

## License

GPL-2.0-or-later, the usual license for NVDA add-ons. See `LICENSE`.
