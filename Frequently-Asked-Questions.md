## My USB device seems not to work.

- Only HID devices are supported at present
- Try using a different device.
- Use a USB hub - some devices don't like being at the root, and most don't mind being connected to a hub - connect a hub.  They're great!.
- If you have a dual MB then check if the USB switch is in the correct orientation.  [How to check...](https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Checking-orientation-of-USB-switch-on-dual-MBs.)

## Can I connect ps/2 and usb keyboards at the same time?

It's possible, though in legacy mode - it gets very confused.  USB keyboards in legacy  imitates the PS2 keyboard by toggling the same lines the PS2 device uses - can cause some odd behaviour.  In MiST mode, the two are totally separate and can be used together.