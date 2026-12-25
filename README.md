# Yamaha YPT-210 / PSR-E213 MIDNAM for Ardour

A MIDI Name Document (`.midnam`) for the Yamaha YPT-210 and PSR-E213 keyboards. With it, [Ardour](https://ardour.org) shows the keyboard's own voice, drum and controller names instead of bare numbers.

## What's included

- **All 375 voices**, with the right Bank Select and Program Change values:

  | Voices | Contents | Bank MSB | Bank LSB |
  |---|---|---|---|
  | 001 | Grand Piano1 | 0 | 112 |
  | 002–129 | Panel voices | 0 | 0 |
  | 130–139 | Drum kits | 127 | 0 |
  | 140–142 | SFX kits | 126 | 0 |
  | 143–334 | XGlite voices | 0 | 1–100 |
  | 335–375 | XGlite sound effects | 64 | 0 |

- **Note names for all 13 drum and SFX kits**, shown in Ardour's piano roll.
- **Controller names** for the continuous controllers the keyboard responds to.

Patch names start with the voice number shown on the keyboard's display, for example `018 Nylon Guitar`.

## Install

1. Copy the file into Ardour's user patch folder. This is the path for Ardour 9; change the number to match your version:

   ```bash
   mkdir -p ~/.config/ardour9/patchfiles
   cp Yamaha_YPT-210.midnam ~/.config/ardour9/patchfiles/
   ```

2. Remove any other `.midnam` file for the YPT-210 or PSR-E213 from that folder. Ardour loads only one file per model and ignores duplicates.
3. Restart Ardour.

## Use

1. Connect a MIDI track's output to the keyboard. The track should not contain an instrument plugin.
2. Make the track tall enough to show the device selector in its header, then choose **Yamaha → YPT-210** (or **PSR-E213**).
3. Choose voices in the track's patch selector, or insert patch changes in the MIDI region.

## Notes

- **Channel 10** offers only the drum and SFX kits. The other channels offer every voice, including the kits.
- **Drum notes are MIDI note numbers.** The owner's manual lists each drum sound twice, and its keyboard numbers are an octave (12) higher than the MIDI numbers. This file uses the MIDI numbers, so the bass drum is note 36.
- **Program numbers** in the owner's manual run from 1 to 128. In the file they run from 0 to 127, as MIDNAM requires.
- **XGlite voices are grouped by bank**, because that is how the keyboard addresses them. If you edit the file, keep one `PatchBank` per MSB/LSB pair. Ardour's patch selector looks banks up by number, so if several share one number, only one of them can be reached.

## Validate

To check the file after editing it, using the DTDs from Ardour's repository:

```bash
base=https://raw.githubusercontent.com/Ardour/ardour/master/share/patchfiles
wget "$base/MIDINameDocument10.dtd" "$base/MIDIEvents10.dtd"
xmllint --nonet --noout --dtdvalid MIDINameDocument10.dtd Yamaha_YPT-210.midnam
```

A warning that the `midi.org` DTD could not be loaded is harmless.

## Sources

Voice, drum and controller data come from the *PSR-E213/YPT-210 Owner's Manual* (Yamaha): Voice List, Drum Kit List and MIDI Implementation Chart.

This project is not affiliated with or endorsed by Yamaha. Product names are trademarks of their respective owners.

## License

[MIT](LICENSE)
