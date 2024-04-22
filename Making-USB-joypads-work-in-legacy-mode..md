The middle board is not connected directly to the JAMMA joystick interface of the ZXTres, and requires a small modification to each core to make it work.

In the XDC file - add the pins:

```
  set_property PACKAGE_PIN AB5 [get_ports xjoy_clk]
  set_property IOSTANDARD LVCMOS33 [get_ports xjoy_clk]
  set_property PACKAGE_PIN AA4 [get_ports xjoy_load_n]
  set_property IOSTANDARD LVCMOS33 [get_ports xjoy_load_n]
  set_property PACKAGE_PIN AA6 [get_ports xjoy_data]
  set_property IOSTANDARD LVCMOS33 [get_ports xjoy_data]
```

To the top level design verilog file:

```
  ....
  input wire xjoy_data,
  output wire xjoy_clk,
  output wire xjoy_load_n,
  ...
```

Then somewhere in the body - connect it to the existing JAMMA interface:
```
  assign xjoy_clk = joy_clk;
  assign xjoy_load_n = joy_load_n;
```

Then connect the jamma_data line alongside the existing one:

```
  .joy_data(joy_data & ~xjoy_data),
```
