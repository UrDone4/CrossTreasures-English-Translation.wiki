# Installing the Patch

## 1. The ROM you need

The patch applies to one specific dump of the Japanese game. Anything else
will fail to patch or produce a broken game.

| | |
|---|---|
| File | `Cross Treasures (Japan).nds` |
| Size | 67,108,864 bytes (64 MB) |
| CRC32 | `44109EE3` |
| MD5 | `84948832cc901fc6fbdf4ac558556019` |
| SHA-1 | `4048b18f3e589e70e58391927c82ca87117d1337` |

This project does not provide ROMs. Dump your own cartridge.

**The "2CH" dump.** A second dump is common: SHA-1
`87282a19f8e382b86b5a71714dc9d8dbc7a1126c` (the one the earlier partial
translation patched). It is the same game with 188 header bytes -- the
cartridge signature -- blanked. The normal patches refuse it; use the
**`_2CH`** patches instead. The result is the same translated game.

To check a file's hash on Windows: `certutil -hashfile "Cross Treasures (Japan).nds" SHA1`.
On macOS / Linux: `shasum -a 1 "Cross Treasures (Japan).nds"`.

## 2. Which patch

All four are on the [Releases page](../releases).

| Patch | Use it if |
|---|---|
| `CrossTreasures_T+En_by_UrDone4_v<version>.xdelta` | **Recommended.** Includes the [built-in friends](Built-in-Friends), so nothing is locked behind local multiplayer. |
| `..._NoFriends.xdelta` | You want the original experience, with friends only from real local play. |
| `..._2CH.xdelta`, `..._2CH_NoFriends.xdelta` | The same two, for the 2CH dump (see above). |

## 3. Applying it

Any xdelta (VCDIFF) patcher works:

* **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or xdelta UI
* **macOS / Linux:** `xdelta3 -d -s "Cross Treasures (Japan).nds" CrossTreasures_T+En_by_UrDone4_v1.0.xdelta CrossTreasures_T+En.nds`
* **Online:** [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) (works on phones too)

Keep the original ROM; the patched file is a new one.

## 4. Where it runs

Tested on:

* a real **3DS with a flash cart**;
* **melonDS** on Windows and Android;
* **Manic Emu** on iOS.

It's an action game with a lot of movement and button use: on a phone, a
controller makes it far more playable than touch controls.

## 5. Saves

* The translation reads Japanese-version saves and vice versa -- the save
  format is unchanged. You can continue a Japanese save in English.
* Emulators name the save after the ROM file. If you rename the ROM, rename
  the `.sav` to match, or the game starts fresh.
* A save that already has friends from real local play keeps them; the
  built-in friends only fill **empty** friend slots.

## Troubleshooting

| Problem | Fix |
|---|---|
| Patcher says the source doesn't match | Check your dump's SHA-1: `4048b18f...` takes the normal patches, `87282a19...` the `_2CH` ones. Anything else is a different or damaged dump. Don't force a patch onto the wrong dump -- the game would be subtly corrupted. |
| White / black screen on boot | Usually a wrong source ROM or a truncated download -- re-patch from a verified dump. |
| Starts a new game instead of continuing | The save name doesn't match the ROM name (see Saves). |
| Co-op Quest guest shows Japanese | Expected -- see [Known Issues](Known-Issues). |
