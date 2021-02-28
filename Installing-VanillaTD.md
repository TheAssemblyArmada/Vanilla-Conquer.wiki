For best results, create a new empty directory to install VanillaTD into. Copy the build artifacts of your platform into this like the game executable (_vanillatd.exe_, _sdl2.dll_ and _openal32.dll_ on Windows).

The paths in the first column are relative to the root directory of your VanillaTD executable. Filename casing doesn't matter on case sensitive filesystems.

We currently do not support the unofficial v1.06c patch by Nyerguds.

Retail
------
If you have physical retail CDs you can copy some of the files directly from them when the CD is mounted.
If you are using the freeware release you can use something like [7-Zip](https://www.7-zip.org/) to directly extract the necessary files from their respective ISO images.

You also need a tool to extract files from SETUP.Z. It's an InstallShield archive.

| File              | Source
| ----------------- | ---------------------------------------------|
| conquer.mix       | GDI or NOD disc: `CONQUER.MIX`
| desert.mix        | GDI or NOD disc: `DESERT.MIX`
| temperat.mix      | GDI or NOD disc: `TEMPERAT.MIX`
| winter.mix        | GDI or NOD disc: `WINTER.MIX`
| sounds.mix        | GDI or NOD disc: `SOUNDS.MIX`
| cclocal.mix       | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| transit.mix       | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| speech.mix        | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| update.mix        | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| deseicnh.mix      | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| tempicnh.mix      | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| winticnh.mix      | GDI or NOD disc, within: `INSTALL/SETUP.Z`
| gdi/general.mix   | GDI disc: `GENERAL.MIX`
| gdi/movies.mix    | GDI disc: `MOVIES.MIX`
| gdi/scores.mix    | GDI disc: `SCORES.MIX`
| nod/general.mix   | NOD disc: `GENERAL.MIX`
| nod/movies.mix    | NOD disc: `MOVIES.MIX`
| nod/scores.mix    | NOD disc: `SCORES.MIX`

Covert Operations
-----------------
TBD