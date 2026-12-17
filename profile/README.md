# Mario Kart 7 Reverse Engineering

## Useful links
### Ghidra
- [How to access our shared Ghidra repository](../GHIDRA.md)
- [Symbol maps for the Download Play child executables](https://tcrf.net/images/8/89/MK7_Download_Play_Child_Symbol_Maps.zip)
   * Additionally, you can find [the symbol maps for Nintendogs + cats here](https://tcrf.net/images/a/a4/NintendogsCats_Symbol_Maps.zip).<br>
     Both *Nintendogs + cats* and *Mario Kart 7* use the same engine, and because the symbol maps for *Nintendogs + cats* are for the full game, they reveal some symbols not present in the *Mario Kart 7* Download Play symbol maps.
- [Scripts to import symbol maps](https://github.com/LoigiFan72/Ghidra-IDA-Map-Import-Scripts).
- [Ghidra's BSim tutorial](https://ghidra.re/ghidra_docs/GhidraClass/BSim/README.html). Used for finding code from one binary in another one (useful for porting symbols from one game executable to another one).

### Additional header documentation
   * [3DS Decompilation Team](https://github.com/ctrdecomp)
   * [acnl-decomp lib headers](https://github.com/RedShyGuy/acnl-decomp/tree/master/lib)
   * https://github.com/PabloMK7/EveryFileExplorer/tree/master/MarioKart/MK7
   * https://github.com/kinnay/NintendoClients/wiki/NEX-Protocols
   * https://nintendo-wiki.pretendo.network/docs/ and https://developer.pretendo.network/home (*Mario Kart 7* uses NEX 2)

### Known, public exploits
  * https://github.com/PabloMK7/ENLBufferPwn
  * https://github.com/PabloMK7/kartdlphax
  * https://github.com/zoogie/kartminer7

### Others
- [Useful notes, speadsheets and others](https://drive.google.com/drive/folders/1SA4hMsJw4gPiC0jozNVZQnm6fIZsNPUW?usp=drive_link). Additionally, [check this page out for more notes](https://tcrf.net/Notes:Mario_Kart_7).
- **CTRProtoHV** v1.0 by PabloMK7, a homebrew tool that allows launching the E3 2010 prototype on an old 3DS or New 3DS with Luma CFW, as well as in the latest version of [the Azahar emulator](https://github.com/azahar-emu/azahar) The README.md file explains how to use it. The source code is in the archives and everything is public domain (Unlicense). [Old 3DS build](https://cdn.discordapp.com/attachments/1431739394578055310/1560314214428446740/CTRProtoHV-1.0.0.zip?ex=6ad394d9&is=6ad24359&hm=9dc96659b24f219f6f9f18faf176a61bf7214a85112f5bea172386a31a1e0eae&), [New 3DS build](https://cdn.discordapp.com/attachments/1431739394578055310/1560314214852202630/CTRProtoHV-1.0.0-n3ds.zip?ex=6ad394da&is=6ad2435a&hm=1812c6a3facf814f02c60cc61319a874ad01e4a8c5bfa4677801dbd9b12ace0e&). A `patches.txt` file with all the fixes and QoL code modifications for the demo is available [here](https://cdn.discordapp.com/attachments/931565059455475782/1557747241693876244/patches.txt?ex=6ad378ab&is=6ad2272b&hm=ee3a4c5bb8f0f5ae59559412dad53851406450c52dd73f311ae38516f924f565&). Using this tool also allows attaching a debugger to the prototype, both by using Luma CFW as well as with Azahar.
- [Vehicle-related notes](https://docs.google.com/document/d/1OHsHC0NAbHimsyQz4msn3q66pZ0ti8HgL1tEv5Kj15U/edit?tab=t.0) (by dm248)
- [decomp.me preset with decompiled functions](https://decomp.me/preset/194)
- [Custom Mario Kart 7 Wiki (File Format documentation)](https://mk3ds.com/)
- [List of various tools for modifying the game's assets](https://docs.google.com/document/d/1iXHI7zIWe7g7o8QMUUqdBQCS7k8uOUq4QWMs5rU0JdQ/edit?tab=t.0) (courtesy of Cats4Life from the CTGP-7 server)
- [General tutorial for 3DS game modding and reverse engineering](https://gamebanana.com/tuts/13395)
- [bindiff](https://github.com/google/bindiff). Used for finding differences between similar binaries (useful for comparing different code between game revisions).
- [C++ demangler](https://www.demangler.com/)

### Related Discord servers:
- [Mario Kart 7 TCRF](https://discord.gg/RAcJShncQ4)
- [CTGP-7](https://discord.com/invite/0uTPwYv3SPQww54l)
- [3DS Game Decompilation](https://discord.gg/dFgw7CwrEX)

## Misc. notes
### Debugging
Mario Kart 7 can be used alongside a debugger in both a real 3DS with Luma CFW (recommended), or an emulator capable of connecting to a debugger client (such as [Azahar](https://github.com/azahar-emu/azahar/releases)). [More info](https://bmaupin.github.io/wiki/other/3ds/3ds-debugging.html).

> [!IMPORTANT]
> If using emulators for debugging, make sure that the **CPU JIT** option is **disabled** before starting the game!

* **If using IDA**: It's best to use IDA Pro version 7.0, as the debugger in this version is less likely to have issues with breakpoints and other elements while debugging. Note that, if using an emulator, there's a chance that you won't be able to write data to memory nor registers using the debugger client.
* **If not using IDA**: devkitARM's own GDB debugger client should work fine, though we personally recommend using [gdb-multiarch](https://packages.msys2.org/packages/gdb-multiarch?variant=x86_64) via WSL or MSYS64 (if using Windows). If using an emulator to debug, ensure to write the statement `set architecture armv6` after opening GDB so that it knows the architecture we're going to debug is ARM specifically.
