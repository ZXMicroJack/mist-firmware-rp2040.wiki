First take latest release (v2.3 at time of writing), and download the file debrick-0203.zip.

[Releases are here](https://github.com/ZXMicroJack/mist-firmware-rp2040/releases)

[Which board do I have single or dual?](https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Which-board-do-I-have%3F)

# Dual Middleboards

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

## ZXTres only

First make sure the SWITCH is switched to the left, fit the top board, grab a USB-A to USB-A cable, hold the BOOTSEL button, and plug to the USB, waiting for a drive to appear on your PC.  Copy *zx3mb2/rp2usb/rp2u-bootstrap.uf2* to the drive.  When the drive disappears, the firmware is written, repeat the process, powering down, then powering up while holding BOOTSEL button for *zx3mb2/rp2usb/rp2u-signed.uf2*.

Remove the top board, and switch the SWITCH to the right, fit the top board, and repeat the above process for the following files:
- common/ct2mgm8ba.uf2
- common/ct8mgm.uf2
- common/luttables2.uf2
- zx3mb2/rp2midi/rp2m-bootstrap.uf2
- zx3mb2/rp2midi/rp2m-signed.uf2

## Neptuno+ (matrix keyboard version only)

First make sure the SWITCH is switched to the left, fit the top board, grab a USB-A to USB-A cable, hold the BOOTSEL button, and plug to the USB, waiting for a drive to appear on your PC.  Copy *neptuno_mb2/rp2usb/rp2u-bootstrap.uf2* to the drive.  When the drive disappears, the firmware is written, repeat the process, powering down, then powering up while holding BOOTSEL button for *neptuno_mb2/rp2usb/rp2u-signed.uf2*.

Remove the top board, and switch the SWITCH to the right, fit the top board, and repeat the above process for the following files:
- common/ct2mgm8ba.uf2
- common/ct8mgm.uf2
- common/luttables2.uf2
- neptuno_mb2/rp2midi/rp2m-bootstrap.uf2
- neptuno_mb2/rp2midi/rp2m-signed.uf2


# Single middleboards

(all Neptuno, Neptuno+, are all singles)

Grab a USB-A to USB-A cable, hold the BOOTSEL button, and plug to the USB, waiting for a drive to appear on your PC.  Copy the first file in the list below to the drive.  When the drive disappears, the firmware is written, repeat the process, powering down, then powering up while holding BOOTSEL button for the next file until all files are copied.

For ZXUno+, place a pair of metal tweezers across the two pads under the text BOOTSEL, then power up, when the USB MSD drive appears copy 
[pico_nuke_pico_generic-1.1.uf2](https://github.com/polhenarejos/pico-nuke/releases/download/v1.1/pico_nuke_pico_generic-1.1.uf2), to erase the flash.  This step is optional, but avoids having to use the tweezer method repeatedly, as with no firmware, the rp2040 will boot to MSD every time, avoiding the fiddly process.

## For ZXTres single middleboard

- common/ct2mgm8ba.uf2
- common/ct8mgm.uf2
- common/luttables2.uf2
- zx3mb1/mistusbxilinx.uf2

## For Neptuno / Neptuno+

- common/ct2mgm8ba.uf2
- common/ct8mgm.uf2
- common/luttables2.uf2
- neptuno/mistusb.uf2

## For ZXUno+

- zxuno_plus/menu.uf2
- common/ct8mgm.uf2
- common/luttables2.uf2
- zxuno_plus/mistusbzx1.uf2
