JAMMA arcade cabinets have a number of switches, which can be connected to the 56 way JAMMA edge connector (note NOT the standard Neptuno / ZXTres edge connector, this is a special connector soon available from [Antonio's webshop](https://antoniovillena.com/) of a specially designed new middleboard.

The switches of the arcade cabinet can be connected to this middleboard, and the firmware can be placed into a mode where these switches are mapped onto DB9 inputs of the Neptuno / ZXTres.  To access this option, select the Platform menu from the "Firmware & Core" menu, "Platform settings"

![image](https://github.com/user-attachments/assets/9868ea75-fb03-4dfb-8d71-d7ab5ec58da2)

move to DB9 mode and press enter

![image](https://github.com/user-attachments/assets/3aeb6f81-1691-46d9-9c5f-d9e283d2e2c1)

Select JAMMA for the JAMMA board, which will disable DB9 entirely, use DB9 for legacy DB9 controllers, or MEGADRIVE for the 6 button controller.

![image](https://github.com/user-attachments/assets/5c71db3e-22ee-42dc-84ce-3c6ffe5c58ca)

You can either set this setting as a temporary option until power down, or set it permanently in the MIST.INI file on the root of the SD card, which will then be applied from power up each time.

Note1: SEGA Megadrive 6 button controllers have not shown all to work, and depending on the status of the JOY_SELECT line from legacy cores, may end up with LEFT and RIGHT permanently pressed.  The driving of this line correctly may be implemented in the legacy core selected, OR may be used with any MiST core, with the caveat that the JOY_SELECT button is not available to drive directly from the middleboard, and requires a modification to the core.

Note2: JAMMA cannot co-exist with DB9 and Megadrive 6 button DB9 controllers, and when one is enabled, the other is disabled.

# Addendum for developers

Required modification to MiST cores for functionality of DB9:

```
module menu_neptuno1p_top(
  ...
  output wire JOY_CLK,
  input wire JOY_XCLK,
  output wire JOY_LOAD,
  input wire JOY_XLOAD,
  input wire JOY_DATA,
  output wire JOY_XDATA,
  output wire JOY_SELECT,
  ...
);

// JAMMA interface
reg joy_select = 1'b1;
always @(posedge JOY_XLOAD) begin
	joy_select <= ~joy_select | ~JOY_XCLK;
end

assign JOY_CLK = JOY_XCLK;
assign JOY_LOAD = JOY_XLOAD;
assign JOY_XDATA = JOY_DATA;
assign JOY_SELECT = joy_select;
```

in QSF file for Neptuno (1 - not plus)

```
set_location_assignment PIN_AA18 -to JOY_SELECT
```

in QSF file for Neptuno+

```
set_location_assignment PIN_A19 -to JOY_SELECT
```

in XDC file for ZXTres

```
set_property PACKAGE_PIN G1 [get_ports joy_select]
set_property IOSTANDARD LVCMOS33 [get_ports joy_select]
```

If your design contains the following statement in the `.xdc` file

`set_property BITSTREAM.CONFIG.UNUSEDPIN Pullnone [current_design]`

Then it is only needed to add the code for the MD6 button if you wish to utilise these buttons in the core.  For cores with only 1 fire button, it is not needed.

If the above statement is not in the `.xdc` file and the JOY_SELECT pin is not used in the design, it will be pulled to 0V and the MD joypad will register the wrong signals.
