Since there are three different FPGAs for ZXTres, and it can get quite complicated, then there is a desire to release all 3 in a new format "ZXT" with all three cores (zx/+/++) in the same file.

The MB firmware detects this format and selects the appropriate version for the FPGA.  This can be deduced by the firmware either by booting to MiST menu on bootup, that way it detects and locks down the FPGA version.  If this method is not reliable enough then it can be overwritten using a new ini file on the root of the SD card, an example below:

/MB.INI

```
[MB]
FPGA_TYPE=0|1|2
```
where 0 is for A35T, 1 is for A100T and 2 for A200T.

The ZXT file contents are 512 bytes padded and it has a 512 bytes header (only first 16 bytes are currently used):

- 00-01: Always "MJ"  (stands for Michael Jackson or something, Michael Jordan...)
- 02-03: MJ Format Version, currently "01 00" (v0.1)
- 04-07: ZXTRES A35T BIT file offset
- 08-0b: ZXTRES A100T BIT file offset
- 0c-0f: ZXTRES A200T BIT file offset

To create this file, a utility probably should be used, but at point of writing none exists yet...  To be continued....