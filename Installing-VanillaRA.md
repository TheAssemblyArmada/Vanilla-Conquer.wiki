For best results, create a new empty directory to install VanillaRA into. Copy the build artifacts of your platform into this like the game executable (_vanillara.exe_, _sdl2.dll_ and _openal32.dll_ on Windows).

The paths in the first column are relative to the root directory of your VanillaRA executable. Filename casing doesn't matter on case sensitive filesystems.

Retail
------
If you have physical retail CDs you can copy the files directly from them when the CD is mounted.
If you are using the freeware release you can use something like [7-Zip](https://www.7-zip.org/) to directly extract the necessary files from their respective ISO images.

| File              | Source
| ----------------- | ---------------------------------------------|
| redalert.mix      | Allied or Soviet disc: `INSTALL/REDALERT.mix`
| allied/main.mix   | Allied disc: `MAIN.MIX`
| soviet/main.mix   | Soviet disc: `MAIN.MIX`

Counterstrike expansion
-----------------------
This is a bit more complicated because some of the MIX files are within an RTPatch binary diff.

| File                   | Source
| ---------------------- | -----------------------------------------------------|
| expand.mix             | Counterstrike disc, inside `SETUP/INSTALL/CSTRIKE.RTP`
| counterstrike/main.mix | Counterstrike disc: `MAIN.MIX`

Aftermath expansion
-------------------
This is a bit more complicated because some of the MIX files are within an RTPatch binary diff.

| File               | Source
| ------------------ | -----------------------------------------------|
| expand2.mix        | Aftermath disc, inside `SETUP/INSTALL/PATCH.RTP`
| hires1.mix         | Aftermath disc, inside `SETUP/INSTALL/PATCH.RTP`
| aftermath/main.mix | Aftermath disc: `MAIN.MIX`


The First Decade DVD (TFD)
--------------------------
This collection includes retail and both expansions and have been repacked to work with the original executables.
To get the data files you need [unshield](https://github.com/twogood/unshield) or equivalent program and extract the files from the multipart archive `data1.cab`.

| File              | Source
| ----------------- | ----------------------------------|
| redalert.mix      | data1.cab: `Red Alert/REDALERT.MIX`
| main.mix          | data1.cab: `Red Alert/MAIN.MIX`
| expand.mix        | data1.cab: `Red Alert/EXPAND.MIX`
| expand2.mix       | data1.cab: `Red Alert/EXPAND2.MIX`
| hires1.mix        | data1.cab: `Red Alert/HIRES1.MIX`

The Ultimate Collection (TUC)
-----------------------------
TBD. IIRC they are laid out exactly as in TFD but as it's an Origin download you can just copy the mix files from the install directory.

Demo
----
Red Alert demo comes in a zip archive and the required files can be extracted from it directly.

| File              | Source
| ----------------- | ---------------------------------------------|
| redalert.mix      | ra95demo.zip: `ra95demo/INSTALL/REDALERT.MIX`
| main.mix          | ra95demo.zip: `ra95demo/INSTALL/MAIN.MIX`