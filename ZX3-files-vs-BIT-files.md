When .BIT files are converted to .ZX3, it strips out some information which is *vitally* important to loading them from SD card - this information is not needed with flash.

Without it, I cannot tell how many bits are needed to initialise the core.

There is a heavy tail on .BIT files, and without this information I'm forced to clock every bit, causing the SD lines to be captured for much longer.

if I have the information, I can tell that the last 8kb is not part of the bitfile, and I can let go of the SD lines.

the DONE pin is not routed to the MB, so I have no way of telling when the core is initialised.

In short .BIT files != .ZX3 files.  The mechanism will do its best to load them, but may be unreliable for the following reasons.

load .BIT files with BIT command or through MiST menu, not ZX3 files.

