Dual Middleboards

First take latest release (v2.3 at time of writing), and download the file debrick-0203.zip.

```
  +------------------------------------------+
  |               oo o        Antonio        |
  |  SWITCH       oo o          Villena      |
  |               oo o        Middle board   |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |               oo o                     o |
  |                  o                     o |
  +------------------------------------------+
```

First make sure the SWITCH is switched to the left, fit the top board, grab a USB-A to USB-A cable, hold the BOOTSEL button, and plug to the USB, waiting for a drive to appear on your PC.  Copy *zx3mb2/rp2usb/rp2u-bootstrap.uf2* to the drive.  When the drive disappears, the firmware is written, repeat the process, powering down, then powering up while holding BOOTSEL button for *zx3mb2/rp2usb/rp2u-signed.uf2*.

Remove the top board, and switch the SWITCH to the right, fit the top board, and repeat the above process for the following files:
- zx3mb2/rp2midi/rp2m-bootstrap.uf2










Switch to left, usb a to usb a cable

Hold button, and copy one file from rp2usb to the drive that appears.

Repeat for all files in rp2usb

Switch to right repeat process for rp2midi.

https://drive.google.com/file/d/10e9suHkPa9Fsi3Ibg2-sBV2TRC52a1Iq/view?usp=drivesdk

In there should be a bunch of files to copy to your sd card