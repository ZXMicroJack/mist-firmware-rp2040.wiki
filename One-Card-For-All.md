For those with Neptuno and ZXTRES platforms, I'm trying to create a way of having a unified SD card for both.

ZXTRES cores are all stored in MIST directory, and Neptuno+ in the root, so there is already separation for the cores between the two platforms.

However, previously the games directories and ROMS would not be found if they were stored as Neptuno.  So I've made a fix.  Old SD card structures will be working fine, but for those who want one card for all, then place games and roms as you would for a Neptuno+, then copy just MIST directory with only ZXTres cores in, no games or ROMs - they will be both found on the root or a directory in the root named after the core (e.g. QL = QL, TurboGrafx16 = TGFX16... etc, and ROMs in the root.

Now the only thing to solve is how to detect which of A35T, A100T and A200T is being used so that we can true one for all (MiSTLita excepted of course)