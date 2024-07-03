Verilog top level.

```
module zx1_top
(
...
	// IO for SD card.
	output wire       sdcCs,
	output wire       sdcCk,
	output wire       sdcMosi,
	input  wire       sdcMiso,

	// reflect pins for ps2 keyboard
	output  wire[ 1:0] ps2kOut,

	// MiST signal pins
	output wire spiDo,
	input wire spiDi,
	input wire spiSck,
	input wire spiSS2,
	input wire spiSS3,
	input wire spiSS4,
	input wire confData0,

	// reflect pins for SD card.
	input wire       sdcCs1,
	input wire       sdcCk1,
	input wire       sdcMosi1,
	output  wire       sdcMiso1
);
...
```

Place these in the top level of the verilog.

```
// pin reflections
assign ps2kOut[1:0] = ps2k[1:0];
assign sdcCs = sdcCs1;
assign sdcMosi = sdcMosi1;
assign sdcCk = sdcCk1;
assign sdcMiso1 = sdcMiso;
```

Pin allocations in the .UCF file.

```
NET "ps2kOut<0>" 		LOC = P41 	| IOSTANDARD = LVTTL;
NET "ps2kOut<1>" 		LOC = P40 	| IOSTANDARD = LVTTL;

NET "spiDi" LOC="P48" | IOSTANDARD = LVCMOS33;
NET "spiSck" LOC="P56" | IOSTANDARD = LVCMOS33;
NET "spiDo" LOC="P58" | IOSTANDARD = LVCMOS33;
NET "spiSS2" LOC="P47" | IOSTANDARD = LVCMOS33;
NET "spiSS3" LOC="P44" | IOSTANDARD = LVCMOS33;
NET "spiSS4" LOC="P45" | IOSTANDARD = LVCMOS33;
NET "confData0" LOC="P51" | IOSTANDARD = LVCMOS33;

NET "sdcCs1" 		LOC = P15 	| IOSTANDARD=LVCMOS33;
NET "sdcMosi1" 	LOC = P23 	| IOSTANDARD=LVCMOS33;
NET "sdcMiso1" 	LOC = P27 	| IOSTANDARD=LVCMOS33 | DRIVE=8 | SLEW=FAST;
NET "sdcCk1" 		LOC = P24 	| IOSTANDARD=LVCMOS33;
```