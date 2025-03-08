The JAMMA middleboard encodes the switches attached to the 56way edge connector, and are mapped onto equivalent MiST signals as follows:

```
MIST SIGNAL  FUNCTION  PIN       PIN  FUNCTION  MIST SIGNAL
===========  ========  ===   |   ===  ========  ===========
                             |   R    SERVICE   SHOULDER_R
SHOULDER_R      TEST    15   |   S    TILT (NC)
SHOULDER_L   1P COIN    16   |   T    COIN  2P  SHOULDER_L
START        1P START   17   |   U    START 2P  START
UP           1P UP      18   |   V    UP    2P  UP
DOWN         1P DOWN    19   |   W    DOWN  2P  DOWN
LEFT         1P LEFT    20   |   X    LEFT  2P  LEFT
RIGHT        1P RIGHT   21   |   Y    RIGHT 2P  RIGHT
B            1P BTN1    22   |   Z    BTN1  2P  B
A            1P BTN2    23   |   a    BTN2  2P  A
X            1P BTN3    24   |   b    BTN3  2P  X
Y            1P BTN4    25   |   c    BTN4  2P  Y
SELECT       1P BTN5    26   |   d    BTN5  2P  SELECT
```

These are mapped onto DB9 signals through the firmware.

