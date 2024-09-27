First decide which board you have... [Which one do I have?](https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Which-board-do-I-have%3F)

# For single board builds....  

Connect a USB-A to USB-A cable from your laptop to your device.

First select the Firmware & Core menu from core menu - F12, press Right, Firmware & Core....
![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/f036f64e-60ba-4860-af29-02663d847614)
Select Update....

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/9114a0ea-29a9-4e44-b8f0-dd61341a5831)

Then copy the appropriate .UF2 file to the drive that appears on your laptop.

This will be mistusb-v2.xxxx.uf2 for Neptuno users, and mistusbxilinx-v2.xxxx.uf2 for ZXTres users.

# For people with dual boards (firmware v2.9 and higher)

Follow single board build procedure, but using rp2m-signed.uf2.

To upgrade the USB cpu, copy RP2UAPP.BIN to the root of the SD card, then go to upgrade menu as above, then select "USB s/w ver. v2.x " item...

![image](https://github.com/user-attachments/assets/59c5bd24-1e5d-4f7b-98ed-7f24fce6a3f4)

Confirm you want to upgrade...

![image](https://github.com/user-attachments/assets/1a322188-abb0-41b2-bba5-35fe00a28aa3)

Screen should then look like this:

![image](https://github.com/user-attachments/assets/f7a55a40-bcdf-4ea4-8899-5460fcbe372f)

When done, it should return back to the FW&Core menu.  This will take some time and will not give a progress update, so please be patient, or a brick is in the making.

# For people with dual boards (firmware below v2.9)

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/50c16955-9f86-4ac6-9311-5e5246f73a15)
Select ZXTres mode.

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/6ab98201-99b5-4626-b2b0-9e13ba9cb85c)
Drop to basic by pressing escape...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/97b2fc8e-e857-4296-9e96-6e3ea32e7f4e)

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/5dbf80b6-5900-4683-9e06-681cad19eef0)
type .mbupd rp2mapp.bin - wait for it to run through the screens...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/913846d3-45c2-4bc7-a71d-b4aeb29a3837)
...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/ed832673-3da2-497b-8d98-e0f8c1c0a684)
...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/b561d03a-b765-4f60-94ca-10015c816511)
...

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/6a55a8f6-b8c9-4ee3-97f7-8942d748b95c)
....  (will it ever end??)

![image](https://github.com/ZXMicroJack/mist-firmware-rp2040/assets/99760421/f7e20aab-652a-4227-bfc7-330f14d247e0)

And on completion, the firmware will reset, and bring up the MiST menu, repeat the process but with RP2UAPP.BIN.
