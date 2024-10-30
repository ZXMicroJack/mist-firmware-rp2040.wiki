Some of the ZXtres / Neptuno hardware is not directly accessible from the firmware.  The simplest solution I found which was to reflect / connect the pins through the FPGA.

This is done in verilog

```
assign joy_clk = xjoy_clk;
assign joy_load_n = xjoy_load_n;
assign xjoy_data = joy_data;
```

And on the top level design file...

```
module zx3top(
.....
  // DB9 data
  output wire joy_clk,
  input wire xjoy_clk,
  output wire joy_load_n,
  input wire xjoy_load_n,
  input wire joy_data,
  output wire xjoy_data
...
)
```

in XDC

```
#Joystick
set_property PACKAGE_PIN V2 [get_ports joy_clk]
set_property IOSTANDARD LVCMOS33 [get_ports joy_clk]
set_property PACKAGE_PIN U2 [get_ports joy_load_n]
set_property IOSTANDARD LVCMOS33 [get_ports joy_load_n]
set_property PACKAGE_PIN W2 [get_ports joy_data]
set_property IOSTANDARD LVCMOS33 [get_ports joy_data]
set_property PACKAGE_PIN AB5 [get_ports xjoy_clk]
set_property IOSTANDARD LVCMOS33 [get_ports xjoy_clk]
set_property PACKAGE_PIN AA4 [get_ports xjoy_load_n]
set_property IOSTANDARD LVCMOS33 [get_ports xjoy_load_n]
set_property PACKAGE_PIN AA6 [get_ports xjoy_data]
set_property IOSTANDARD LVCMOS33 [get_ports xjoy_data]
```

In quartus

```
# joysticks in
set_location_assignment PIN_AD4 -to joy_clk
set_location_assignment PIN_AC4 -to joy_load
set_location_assignment PIN_AD3 -to joy_data
set_location_assignment PIN_A19 -to joy_select

# joysticks from mb
set_location_assignment PIN_AF4 -to joy_xclk
set_location_assignment PIN_AE3 -to joy_xload
set_location_assignment PIN_AF5 -to joy_xdata
```
