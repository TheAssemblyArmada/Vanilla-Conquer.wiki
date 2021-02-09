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

Demo
----
Red Alert demo comes in a zip archive and the required files can be extracted from it directly.

| File              | Source
| ----------------- | ---------------------------------------------|
| redalert.mix      | ra95demo.zip: `ra95demo/INSTALL/REDALERT.MIX`
| main.mix          | ra95demo.zip: `ra95demo/INSTALL/MAIN.MIX`