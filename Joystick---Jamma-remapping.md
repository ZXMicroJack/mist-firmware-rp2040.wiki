in MIST.INI

To map a joypad control to a key,
```
[mist]
joy_key_map=xxxx,yy
```
where xxxx is the joypad mapping (see table below)
and yy is the USB HID keyscan code from the figure below.

To remap joypad controls globally:
```
joystick_remap=00db,00z1,xxxx,xxxx,xxxx ; for jamma p1 / joypad 1
joystick_remap=00db,00z2,xxxx,xxxx,xxxx ; for jamma p2 / joypad 2
```

or specific to a particular core, assuming CORENAME...

```
[CORENAME]
joystick_remap=00db,00z1,xxxx,xxxx,xxxx ; for jamma joypad 1
joystick_remap=00db,00z2,xxxx,xxxx,xxxx ; for jamma joypad 2
```
where xxxx is one of the above joypad mappings, and z is one of:
- 0 remap all
- 1 remap DB9
- 2 remap JAMMA
- 3 remap MEGADRIVE

For example, a normal mapping would be:
```
; jamma        vid  pid  rt   lt   dn   up   btn1 btn2 sel  sta  btn3 btn4 coin tst
;
;                                            a    b    sel  sta
; usb          vid  pid  rt   lt   dn   up   btn1 btn2 btn3 btn4 x    y    lh   rh   lh2  rh2  lh3  rh3
joystick_remap=00db,0001,0001,0002,0004,0008,0010,0020,0040,0080,0100,0200,0400,0800,1000,2000,4000,8000

```

To swap buttons `coin` and `btn4` for jamma, db9 and megadrive
```
joystick_remap=00db,0001,0001,0002,0004,0008,0010,0020,0040,0080,0100,0400,0200,0800,1000,2000,4000,8000
```

To swap buttons `coin` and `btn4` for jamma only for p1
```
joystick_remap=00db,0021,0001,0002,0004,0008,0010,0020,0040,0080,0100,0400,0200,0800,1000,2000,4000,8000
```

To swap buttons `coin` and `btn4` for megadrive only for p2
```
joystick_remap=00db,0032,0001,0002,0004,0008,0010,0020,0040,0080,0100,0400,0200,0800,1000,2000,4000,8000
```

To swap all DB9 joypads (or JAMMA players) under `[MIST]` or `[CORENAME]` add the setting:
```
joystick_db9_swap=1
```

USB Key Scancodes
-----------------

![image](https://github.com/user-attachments/assets/2fe2d042-b1a0-4bc9-b080-ae38fcc472e4)

```
Joypad padding
--------------
RIGHT 0001
LEFT  0002
DOWN  0004
UP    0008
BTN1  0010
BTN2  0020
BTN3  0040
BTN4  0080
X     0100
Y     0200
L     0400
R     0800
L2    1000
R2    2000
L3    4000
R3    8000
```