By Zaspath on the Llama Boards discord
[Crystal_WDM-4.10.3010.zip](https://github.com/user-attachments/files/20418694/Crystal_WDM-4.10.3010.zip)


So it may not be to everyone's taste, performance may be a little degraded, but I certainly rate the CS4237B Dell 3.01 WDM drivers over the VxD, mostly because I totally lost all CD audio with them and had mixed results with Deamon Tools. I've tweaked the attached WDM driver INF to maximise the SB Line volume for DreamBlaster/MT32-Pi users, it's still low, but better than the default.

## Benefits
* DirectSound seems to work (I found quite a few failed trying to load DirectSound, Unreal Gold, GLQuake etc).
* CD Audio works AND from USB drives.
* DOS sound appears to be working fine
* It's nice playing GLQuake with CD Audio from a USB DVD Rom drive!

## Issues/Caveats
* For the love all that is holy, never turn up SRS in the Mixer - Deafening noise alert :surpriseddoomguy:
* DOS Sound is much lower, BUT you can use CWDMIX before loading a game to fix that (having it in your Autoexec.bat doesn't stick once Windows has loaded).
* Occasional hung notes from DreamBlaster, not sure why.
* There will be some quirks to DOS sound in Windows I'm sure, more so than the VxD drivers, your milage may vary, I did some quick tests, Duke 3D, Blood, Doom, Heretic, Tyrian 2000 (FM Sound didn't sadly) all worked, still better to play DOS games in DOS 🙂