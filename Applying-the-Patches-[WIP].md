# Applying the Patches [WIP]

## What you will need:
* This [test .bcstm](https://github.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/blob/master/bgm_nj_vs_norapoke.dspadpcm.bcstm?raw=true) file. It will replace the Sun/Moon Wild Pokemon Battle music with a mashup of RSE/ORAS's Wild Pokemon Battle music.

## What you will need from the [Prerequisites & File Setup](https://github.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/wiki/Prerequisites-&-File-Setup-%5BWIP%5D) page:
* LunarIPS
* The IPS Patches zip**

** If you are using the latest nightly version of Luma3DS, you should have already chosen an .ips file to put inside of `luma/titles/0004000000164800` folder (for Pokemon Sun) or `luma/titles/0004000000175E00` folder (for Pokemon Moon) then go to the [Testing the Patch] section.


## What you will need from the [Using GodMode9](???) page:
* The decompressed code.bin from the v1.1 update


## An Overview of [SciresM's SunMoon Patches](https://github.com/SciresM/SunMoonPatches)
From SciresM's [SMPatcher GitHub releases](???) page:
* Allows for the resigning of any QR type, via hooked QR decryption.
* Allows for the scanning of Injection QRs, generatable via PKHeX
* Grants unlimited QR scans/day
* Enables one to scan the same QR multiple times.
* Optionally, disable outlines from being drawn.

***

* If you installed the latest version of Luma3DS, please go to the following section.
* If you installed the latest nightly version of Luma3DS, please go to [this section](https://github.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/wiki/Applying-the-Patches-%5BWIP%5D/_edit#using-the-latest-nightly-version-of-luma3ds).

***

## Using the latest version of Luma3DS
* If you do not want to set up the SaltySD patch, please go to the [Applying SunMoon Patches](https://github.com/KunoichiZ/SunMoon-SaltySD-Guide/wiki/_new#applying-sunmoon-patches) section.
* If you do not want to set up the SunMoon Patches, please go the [Applying SaltySD Patch](https://github.com/KunoichiZ/SunMoon-SaltySD-Guide/wiki/_new#applying-saltysd-patch) section. 
* If you want to set up both SunMoon Patches and SaltySD, go to the [Applying Both Patches](https://github.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/wiki/Applying-the-Patches-%5BWIP%5D/_edit#applying-both-patches) section. 

### Applying SunMoon Patches


### Applying SaltySD Patch


### Applying Both Patches

## Using the latest nightly version of Luma3DS

## Testing the Patch with the latest nightly version of Luma3DS
1. Make sure that you can see your file extensions on whatever computer you are using.
2. Place the `bgm_nj_vs_norapoke.dspadpcm.bcstm` file inside of your `SaltySD/SunMoon/data/sound` folder. 
3. Put your SD card back into your 3DS, press and hold the Select button to boot into your Luma3DS configuration, and make sure that Enable game patching is enabled [enabled looks like this: (x)]
4. Start Sun or Moon and encounter a wild Pokemon. If all goes well, the Wild Pokemon Battle Music should be replaced with our custom .bcstm.

## Testing the Patch with the latest stable version of Luma3DS
1. Make sure that you can see your file extensions on whatever computer you are using.
2. Place the `bgm_nj_vs_norapoke.dspadpcm.bcstm` file inside of your `SaltySD/SunMoon/data/sound` folder. 
3. Place your `0004000000164800.bin` (for Pokemon Sun) or `0004000000175E00.bin` file (for Pokemon Moon) inside of your `luma/code_sections` folder. If you have both games, you can place both patched .bin files inside of the `code_sections` folder.
4. Put your SD card back into your 3DS, press and hold the Select button to boot into your Luma3DS configuration, and make sure that `Enable region/language emu. and ext. .code` is enabled [enabled looks like this: (x)]
5. Start Sun or Moon and encounter a wild Pokemon. If all goes well, the Wild Pokemon Battle Music should be replaced with our custom .bcstm.

***

* If you want to make changes to any of the music in Sun and Moon, I've made a list of what the .bcstms are, available [here](https://raw.githubusercontent.com/KunoichiZ/SunMoon-SaltySD-QR-Injection-Guide/master/SunMoon%20.bcstms.txt). Place the .bcstm you want in your `SaltySD/SunMoon/data/sound` folder and make sure to name it to THE EXACT NAME as I have it in that text file. For example, to replace the Pokemon Center music, rename the .bcstm you placed in your `SaltySD/SunMoon/data/sound` folder (not the .bcstm from above) to `bgm_nj_pokecen.dspadpcm.bcstm`.