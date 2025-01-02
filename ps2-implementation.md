MiST architecture is the input devices being connected to the CPU and firmware providing all inputs.  MiST itself doesn't have a PS/2 input (so it appears to me).  PS/2 is provided to the cores via an emulated port waggling in the FPGA core itself, and keypresses are provided through USER_IO channel.

PS/2 was added in only AVillena hardware, the CPU reading the PS/2 keypresses / mouse movements and passing them through the USER_IO channel, along with the USB versions of the same.

PS/2 mouse and keyboard are connected to both FPGA and to CPU in Neptuno / ZXTres architecture.  In MiST modes, these lines are sensed and driven by the CPU, and with legacy, or non-MiST cores, they are sensed by the FPGA, and driven also from the CPU, converting from the USB keyboard and mouse to PS2 signals.

One of the side-effects - an issue I've never been able to solve (yet), is that keyboards that switch USB / PS2 are unable to detect PS2 mode, and are stuck in USB mode.  I think this may be related to line levels, as I'm unable to awaken it using GPIO levels from the RP2040.