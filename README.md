# Jolin 3D files

This repository hosts the 3D files used on [jolin.tech](https://jolin.tech): the interactive model viewers on the module pages, the free components library and the Nomad Builder.

Different parts of this repository are released under different terms. Check the table before reusing anything.

| Folder / files | What it is | License |
|---|---|---|
| `components/` | Free Eurorack 3D CAD library (75 hardware parts) | **CC BY 4.0** |
| `*.glb`, `*.png` in the root | 3D models and previews of Jolin modules | © Jolin di Federico Intrisano, all rights reserved. Personal use only (see below), except `be2n.glb`, which follows the BE2N DIY license (CC BY-NC-SA 4.0) |
| `models/` (incl. `modules-lite/`, `modules-lite-light/`) | Module, case and accessory models used by the Nomad Builder | © Jolin di Federico Intrisano, all rights reserved. Personal use only (see below) |
| `nomad-builder.js`, `nomad-builder.meta*`, `3D_viewer_script.txt` | Nomad Builder and viewer code | © Jolin di Federico Intrisano, all rights reserved |
| `brand/`, `icons/`, `start-previews/` | Logos and interface graphics | © Jolin di Federico Intrisano, all rights reserved. "Jolin" and the Jolin logo are trademarks of Jolin di Federico Intrisano |
| `fonts/Newstroke.ttf` | Newstroke typeface (third party) | See [fonts](#fonts) |

"All rights reserved" files are published only so that jolin.tech can display them. Any use beyond the personal use described below (selling, workshops, courses or events, sharing or redistribution, even free of charge) requires our written permission.

## Personal use

You may build, modify and use Jolin designs for your own personal, non-commercial use only. You may not sell them or products based on them, use them in workshops, courses or events without written permission from Jolin, or share or distribute them or any derivative, even free of charge.

## Free Eurorack 3D CAD Library (`components/`)

**75 accurate hardware parts for Eurorack design.**
GLB files are in `components/`. STEP files are part of the download on [jolin.tech/componentslibrary](https://jolin.tech/componentslibrary).

This free library contains 75 accurate 3D models of the hardware components we use in our own Eurorack module designs at **Jolin**.

The collection includes interactive **GLB** files for web visualization and **STEP** files for CAD software, making it easy to plan panel layouts, verify clearances, and integrate real-world components into your projects.

Each model is based on a real component, providing reliable references for DIY builders, hardware designers, and Eurorack manufacturers.

### Included categories

- Jacks: Thonkiconn, PJ301BM, PJ301CM, PJ366ST
- Potentiometers: Alpha RV09, RD901F, RD902F, RV112FF
- Knobs: Rogan, Davies, T18, Micro
- Switches: toggle, push, slide, latching
- Faders
- LEDs
- Headers and connectors
- JST, IDC and Eurorack power cables
- Standoffs and spacers
- Screws, nuts, washers and rivets
- Vactrols and optocouplers
- Panel hardware and assembly accessories

### Support

If you find this library useful and want to support future free projects, you can:

- [Make a donation](https://jolin.tech/componentslibrary)
- [Browse the Jolin shop](https://jolin.tech/shop)

### License

The files in `components/` are licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**: https://creativecommons.org/licenses/by/4.0/

You are free to use, copy, modify, and distribute these files, including for commercial purposes, as long as appropriate credit is given to the original author.

Please credit the library as:

```text
Jolin Eurorack 3D CAD Library — https://jolin.tech — CC BY 4.0
```

This license applies only to `components/`. It does not cover any other file in this repository.

## Fonts

`fonts/Newstroke.ttf` is a TrueType conversion by zeankun.dev (https://github.com/zeankundev/newstroke) of **Newstroke**, the stroke font of KiCad (https://kicad.org) created by Vladimir Uryvaev. It is not a Jolin work and is not covered by the licenses above. The converted TTF is published by its author under CC0 1.0. The original KiCad font is distributed with KiCad (font build tools: CC BY; KiCad source: GPL-2.0-or-later).
