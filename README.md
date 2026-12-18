# ICO for New Nintendo 3DS (unofficial port) - 0.9.0

An unofficial native port of ICO (PlayStation 2) to the **New Nintendo 3DS**.
**No game data is included.** You need an image of your own ICO disc.

## What you need

- A **New** Nintendo 3DS, New 3DS XL or New 2DS XL (the old 3DS / 2DS is not supported)
  with custom firmware (Luma3DS).
- An ISO image of **your own European (PAL) ICO disc, SCES-50760**. Other versions do not work.
  It must be a plain `.iso` (2048-byte sectors). Convert `.bin/.cue`, `.chd` or `.cso` to `.iso` first.
- For sound: `sd:/3ds/dspfirm.cdc` (run the homebrew **DSP1** once to create it).
- About 900 MB free on the SD card for the ISO.

## Where the ISO goes

Copy your disc image to the SD card **exactly here**, with **exactly this name**:

```
sd:/3ds/ico/ICO.iso
```

That is: SD card root -> folder `3ds` -> folder `ico` -> file `ICO.iso`.
Both the CIA and the 3DSX read the ISO from this same place.

## Installation

Unpack `ico-0.9.0-sd.zip` to the root of the SD card. It creates:

```
sd:/3ds/ico/ico.3dsx                     the program for the Homebrew Launcher
sd:/3ds/ico/PUT_ICO.iso_HERE.txt          reminder - put your ICO.iso next to it
sd:/3ds/ico/README.md                     this file
sd:/3ds/ico/LICENSE.txt
sd:/3ds/ico/THIRD_PARTY_NOTICES.txt
sd:/cias/ico-0.9.0.cia              the HOME Menu version
```

Then use **one** of the two ways to start it:

- **HOME Menu (CIA):** install `sd:/cias/ico-0.9.0.cia` with FBI
  (`SD` -> `cias` -> `ico-0.9.0.cia` -> `Install CIA`). ICO then appears on the HOME Menu.
  Installing a newer version later replaces the old one; your saves stay.
- **Homebrew Launcher (3DSX):** open the Homebrew Launcher and start `ico`.

Finally copy your `ICO.iso` to `sd:/3ds/ico/ICO.iso` and start the game.
You can delete `sd:/cias/ico-0.9.0.cia` after installing it.

## Files the game writes

All in `sd:/3ds/ico/`: saves in `memcard/`, settings in `config.toml`, and a diagnostic log
`boot-report.txt` (attach it when you report a problem).

## Problems

| Message on screen | What to do |
| --- | --- |
| `ICO.iso was not found` | The file is not at `sd:/3ds/ico/ICO.iso` - check the folder and the name (also the `.iso` extension when Windows hides extensions). |
| `The disc image cannot be used` | The file is not a plain ISO or was not copied completely. |
| `This disc image is not supported` | It is not the PAL disc SCES-50760. |
| `New Nintendo 3DS required` | The port needs the memory and CPU of a New 3DS. |
| `The game will have no sound` | `sd:/3ds/dspfirm.cdc` is missing - run DSP1 once. |

## License

See `LICENSE.txt`. You may share and modify this release, but every redistribution and every
modified version must credit **"ICO 3DS port by Faefolk333"** with a link to https://github.com/Faefolk333/ICO-3DS.
Third-party components: `THIRD_PARTY_NOTICES.txt`.

ICO is a trademark of Sony Interactive Entertainment. This project is not affiliated with,
endorsed or sponsored by Sony Interactive Entertainment, Team Ico or Nintendo.
