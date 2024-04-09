Plug in a USB HID (must be HID) joypad, power up the device, and press F12 and right for system menu.

Select 'Input devices'
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/6a64e6c2-6e9c-400f-9a59-1081a89ddb93)

Select 'USB status'
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/99f004b5-0593-4be4-be51-679b132c3f6d)

If the USB switch is in the correct orientation for MiST (to the right), then the Joypad should appear in position 1, and push the DB9 down the list to position 2+3.
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/272601ef-e699-4495-ac7f-1175d82850b1)

Unplugging the USB joypad, should move the two DB9 joysticks up to position 1+2 again.
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/28516d0b-5bcc-4a65-9a7f-f8b3a91cd207)

If the USB switch is in the incorrect status (to the left), then inserting and removing USB joypad will make no change to the USB list.  If you are experiencing problems with USB devices it is worth checking if this test fails that the switch is in the correct position.