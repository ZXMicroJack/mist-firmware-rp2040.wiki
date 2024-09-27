Some cores use the SELECT or START buttons on the joypad for real controls, so there may be a desire to use a different control altogether.  The way to do this, is to update the config file for that core - that is the config file that is saved when you save settings from the main MiST menu, for example:

QL.CFG (for Sinclair QL)

and change the lines

```
[CFG]
STATUS=0x0
JOYMENU_SELECT=6
JOYMENU_START=7
```

and change JOYMENU_STATUS to one of the following.

```
0 - JOY_RIGHT
1 - JOY_LEFT
2 - JOY_DOWN
3 - JOY_UP
4 - JOY_A
5 - JOY_B
6 - JOY_SELECT
7 - JOY_START
8 - JOY_X
9 - JOY_Y
10 - JOY_L
11 - JOY_R
12 - JOY_L2
13 - JOY_R2
14 - JOY_L3
15 - JOY_R3
```

Note this only remaps the control for controlling the menus.

0z0e - hope you enjoy this, I did it for you!
