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

- **18 instrument groups**, such as Piano, Organ and Strings, that put the panel and XGlite voices together.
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
3. Choose a voice in one of Ardour's two patch dialogs.

### By instrument: patch changes in a region

Insert a patch change in a MIDI region, or edit an existing one. The **Patch Bank** list starts with the instrument groups. Choose a group, then a patch.

If the patch you want is already showing after you choose a group, check that the Bank MSB and LSB are right before you click OK. Ardour doesn't update them until you choose a different patch. If they're wrong, choose another patch and then switch back.

### By bank: the patch selector grid

The grid always shows one MIDI bank at a time, so it can't be grouped by instrument. The bank names list the main instruments in each bank instead, for example `160-165 XGlite: Strings, Synth Lead`.

## Notes

- **Channel 10** offers only the drum and SFX kits. The other channels offer every voice, including the kits.
- **Drum notes are MIDI note numbers.** The owner's manual lists each drum sound twice, and its keyboard numbers are an octave (12) higher than the MIDI numbers. This file uses the MIDI numbers, so the bass drum is note 36.
- **Program numbers** in the owner's manual run from 1 to 128. In the file they run from 0 to 127, as MIDNAM requires.
- **Voices are listed twice in the file**, once by instrument and once by MIDI bank, because Ardour's two dialogs work differently. A comment at the top of the file explains the layout. If you edit a voice, change it in both places.
- **Groups** follow the panel voice categories in the owner's manual. XGlite voices go in the group of the panel voice with the same program number, so a few land in unexpected places. For example, `242 Nylon Electric Piano` is in Synth Effects.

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
