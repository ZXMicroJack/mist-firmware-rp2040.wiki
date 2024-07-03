Since the JTAG port is being used by the firmware, I've placed the ability to load core over USB.

In the debrick-0207.zip (see releases) in /zxuno_plus/mistzx1_nousb.uf2), upload firmware to the "middle" board.  To load cores over JTAG, then select the core JTAGMODE.  If using linux, then execute the following script to upload the core to the board over the USB serial port.

```
#!/bin/bash
fn=*corename.bit*
size=`stat ${fn} | grep Size | awk '{ print $2 }'`
echo "${size}" > /dev/ttyACM0
cat ${fn} > /dev/ttyACM0
dd if=/dev/zero of=/dev/ttyACM0 bs=512 count=1
```

At some point I'll get the USB serial port going, then the special build will not be needed.