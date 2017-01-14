# Prerequisites & File Setup [WIP]

This was done on a Surface 3 running Windows 10. I cannot provide support for OS X or Linux computers, sorry.

## Items you will need
* 3DS with custom firmware (preferably A9LH). If you don't have this, please follow [Plailect's arm9loaderhax guide](http://3ds.guide/).
* The latest version of [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases) (at the time of writing this, v6.6 was the latest and the repo was hacked, so the download link doesn't work) [will provide my own arm9loaderhax.bin file soon]
* The latest version of [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases)
* A CIA of Pokemon Sun or Moon (can be found on that iso site). We will use this to find the file names of what we want to replace.
* Sun and Moon v1.1 update downloaded, from that iso site as a CIA, the eShop, or from freeShop (when it gets added)
* [LunarIPS](http://fusoya.eludevisibility.org/lips/)
* [These IPS patches](https://github.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/blob/master/IPS%20Patches.zip)
* The v5.5 & v5.6 of Asia81's [PackHack aka HackingToolkit3DS](https://github.com/Asia81/HackingToolkit3DS/releases) (download PackEnglishV5.6 & PackEnglishV5.5)

## PC File Setup
1. On your Desktop, make a folder called `SaltySD Setup`.
2. Download and extract the IPS Patches zip to your `SaltySD Setup` folder.
3. Download and extract LunarIPS to your `SaltySD Setup` folder. 
4. Download and extract the HackingToolkit3DS v5.5 zip to your `SaltySD Setup` folder. Navigate to `PackEnglishV5.5/PackEnglishV5.5/PackHack`. Launch SetupUS.exe and let it install.
5. Download and extract the HackingToolkit3DS v5.6 zip to your `SaltySD Setup` folder. Overwrite any files.

## SD Card File Setup
1. Download the latest version of Luma3DS, extract it, and move it to your SD card's root, overwriting your existing file.
2. On your SD card's root, make a folder called `saltysd`. Inside of that folder, make a folder called `SunMoon`.
3. Inside of your luma folder, make a folder called code_sections.
4. Download and extract the latest version of Decrypt9 to your computer. Move the .bin file to your `/luma/payloads/` folder. Rename that .bin file to x_Dec9.bin.
5. If you downloaded the v1.1 update CIA from that iso site, move the .cia to your `/files9/D9Game` folder. If you do not have a `files9` folder or a `D9Game` folder, make one.
6. Put your SD card back into your 3DS, press and hold the Select button to boot into your Luma3DS configuration, and make sure that `Enable region/language emu. and ext. .code` is enabled [enabled looks like this: (x)]
7. If you downloaded the update CIA from that iso site, install it with FBI. If you have access to the eShop or freeShop, download the update for which game you have.

***

After you have everything setup, go to the [Decryption and Extraction](https://github.com/KunoichiZ/SunMoon-SaltySD-Guide/wiki/Decryption-and-Extraction-%5BWIP%5D) page.