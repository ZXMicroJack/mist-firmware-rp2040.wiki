The ZXTres is based upon the ZXUno design with the ZX spectrum core in FPGA flash and space for a number of other cores.  The flash can become corrupt, and if the spectrum core can no longer be booted, then the easiest way of recovering it is via a JTAG tool, with selection of the FLASH16M.ZX3 file downloadable from ...

If you have no JTAG tool then it is possible to recover, (albeit very slowly) via the middle board.  Take the recovery FLASH16M.ZX3, and place it on an SD card formatted with FAT32, and the base MiST files for ZXTres, corresponding to your FPGA model A35T / A100T or A200T.

Download the [Recovery core:](https://github.com/ZXMicroJack/zxtres-recovery/releases/tag/v1): placing the appropriate version on the SD card.  Boot the ZXTres to the MiST menu, and select recovery-aXXX.bit.  You should see the following menu, if not press SCROLL LOCK to switch to VGA mode:

![image](https://github.com/user-attachments/assets/aa087bfb-876c-4903-8cfb-c6d710621138)

Select WRITE fpga flash.

![image](https://github.com/user-attachments/assets/cf50b12b-3012-4078-b58a-13b2d58bbe7f)

Select the FLASH16M.BIN appropriate for your platform (corresponding to A35T A100T or A200T).

![image](https://github.com/user-attachments/assets/5fb51a92-3c99-4f14-a9ed-d09f7641ce67)

It will then program the device in 4k chunks, reporting each chunk.  16M should take around 20 minutes, so good time to get some coffee or go for a run.

When done, it will return back to the menu.  If there's an error, the error will appear on the screen for 5 seconds.  It's not perfect which is why it's V1 still :).