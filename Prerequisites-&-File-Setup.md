# Prerequisites [WIP]

This was done on a Surface 3 running Windows 10. I cannot provide support for OS X or Linux computers, sorry.

* 3DS with custom firmware (preferably A9LH). If you don't have this, please follow [Plailect's arm9loaderhax guide](http://3ds.guide/).
* The latest version of [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases) (at the time of writing this, v6.6 was the latest)
* The latest version of [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases)
* A CIA of Pokemon Sun or Moon (can be found on that iso site). We will use this to find the file names of what we want to replace.
* Sun and Moon v1.1 update downloaded, from that iso site, the eShop, or from freeShop (when it gets added)
* [LunarIPS](http://fusoya.eludevisibility.org/lips/)
* These IPS patches (insert link here)
* Latest version of Asia81's [PackHack aka HackingToolkit3DS](https://github.com/Asia81/HackingToolkit3DS/releases) (download PackEnglishV5.6)

## PC File Setup
1. On your Desktop, make a folder called `SaltySD Setup`.
2. Download and extract the IPS Patches zip to your `SaltySD Setup` folder.
3. Download and extract LunarIPS to your `SaltySD Setup` folder.
4. Download and extract the HackingToolkit3DS zip to your `SaltySD Setup` folder. Navigate to `PackEnglishV5.6/PackEnglishV5.6/PackHack`. Launch SetupUS.exe and let it install.

## SD Card File Setup
1. Download the latest version of Luma3DS, extract it, and move it to your SD card's root, overwriting your existing file.
2. On your SD card's root, make a folder called `saltysd`. Inside of that folder, make a folder called `SunMoon`.
3. Inside of your luma folder, make a folder called code_sections.
4. Download and extract the latest version of Decrypt9 to your computer. Move the .bin file to your `/luma/payloads/` folder. Rename that .bin file to x_Dec9.bin.
5. If you downloaded the v1.1 update CIA from that iso site, move the .cia to your `/files9/D9Game` folder. If you do not have a `files9` folder or a `D9Game` folder, make one.

After you have everything setup, go to the Decrypting page.