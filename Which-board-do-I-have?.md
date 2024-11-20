# A question that gets asked frequently is the Dual vs Single CPU board.

Single CPU board has one RP2040 device, and was the initial middle board provided to developers.  This is shaped like a midi board on the ZXUno.

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/5321c169-8bb8-400b-82d2-57c46bd5384f)

Also there's another "middle" board for the ZXUno+ shown below:

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/41cc9bf9-82b0-4c6d-9910-18228d20354b)

Dual CPU board has all the same components as the single, but it has an extra RP2040 device.  These were initially only sold for ZXTres, and were to be the de-facto.  Later, singles were made standard for normal ZXTres / Neptunos, and duals only used for matrix keyboard versions.  This one is shaped more square, and it has a switch in the top left.  The earlier ZXTres firmware the USB and PS2 was handled by the left RP2040, and MIDI, fpga programming and everything else by the right CPU, and the switch was advised to be kept to the left hand side to allow USB to connect to the left CPU.

As a rule of thumb, ZXTres could be either single or dual, but matrix keyboard versions of either Neptuno or ZXTres are *always* duals.

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/06fc0d38-e014-42c5-96de-bd8f39149763)

On movement to MiST firmware, the software design changed, and it was better to have the switch pointed to the right, as USB is now handled on the right CPU.  When using a Dual CPU with MiST software, make sure this switch is to the right.  [How to check which way the switch is without dismantling the unit.](https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Checking-orientation-of-USB-switch-on-dual-MBs.)

# How to tell which one I have without dismantling my unit.

Boot up, select ZXTRES from MiST core menu.

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/b953989b-6c54-4916-a7d9-a0afc732d263)

Type .mbinfo.

On a single CPU board, you might see something like this...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/fb98cfa4-042c-4d6a-b0ae-bfa64121821f)

Wheras, a dual, you'll see more like this...  
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/c6742dd9-2879-4dc0-99f9-48b83ea11544)

which will disappear after a second, as the .mbinfo was designed for the old firmware, and issued a reset right after leaving the comms mode of the middleboard.  The single CPU one doesn't have this comms module, as the bootstrap was not needed - there are easier methods of updating it.

Another way to tell which build you have of MiST is to hit F12 from the core menu, move right, select Firmware & Core, you should see a FILE s/w/ ver. v2.x then some letters....  like below:

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/8bc7ccd5-aa1f-44fc-b2a5-9b186a67a778)

Key for this version is: v2.M XXX,
where M => minor version
      XXX => X for Xilinx A for Altera, followed by MB1 for single CPU, and MB2 for dual CPU, and N+ for Neptuno+ builds.

All Altera based boards (for Neptuno / + will be singles), also ZXUno+ boards.

The future deployment of devices will be with a Single device, unless with a matrix keyboard, which will then use one of the CPUs for keyboard scanning.  However, all builds will be maintained for as long as the hardware exists.


