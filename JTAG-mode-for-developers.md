One of the challenges posed by core developers is in the sequencing of starting a core in MiST.  The firmware is in control of the FPGA rather than the other way around of the original design for ZXTres.  So this means that a core programmed in by JTAG will not follow the same sequence of initialisation as one loaded from disk - the firmware is not aware of any changes.

Therefore I've added a feature as requested by Mr Kyp - who makes exceedingly good cores.  On ZXTres, create a zero byte length file in the *MIST* directory by creating a new text file, and renaming it *JTAGMODE.BIT*, or on linux using ```touch JTAGMODE.BIT```.

On the Neptuno / Neptuno+ boards, the file should be called JTAGMODE.RBF, and should be in the root of the SD card.

From the core menu, or any MiST core from the core selection, select this file.  The firmware enters a special mode where it polls the core every second for 60 seconds, which gives enough time to program a core in via JTAG.  When it detects it is a valid MiST core, then it will try to load ROMs etc.

If the core menu starts up, then either no MiST core was detected, or you didn't activate the JTAG in time.
