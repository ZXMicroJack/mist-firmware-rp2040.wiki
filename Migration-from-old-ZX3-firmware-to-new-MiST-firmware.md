Basically at this phase, if you know you have a single, you have a single, and you use the mb1 firmware, and unpack the mb2 version relevant to your FPGA onto the SD card.  If you know you have a double, or are uncertain, then you probably have a dual.  You use the mb2 version relevant to your FPGA

So A35T single - mist-zx3-a35t-mb2-XXXX.zip onto SD, and mist-zx3-fw-only-mb1-XXXX.zip using the bootsel method - if you have one you know what it is.

A200T single - as above but with mist-zx3-a200t-mb2-XXXX.zip
A35T dual - mist-zx3-a35t-mb2-XXX.zip onto SD, and run UPG2MIST.TAP.  Start ZXTRES.BIT (0 bit file) to start ZXTRES mode.

And run UPG2MIST.TAP -  a wonderfully helpful migration script written by our very own Inacio....  Thanks, man!

If all is successful, you should see this at the end of the process. 
![IMG_20240320_193305_197](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/5ba046c2-59f5-4401-8b37-eb29649cee8a)
