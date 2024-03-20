On top level

        input        SD_SCK,
        input         SD_MISO

and on invoking mist modules:

mist guest
(
  ...
 .SPI_DO_IN      (SD_MISO),
 .SPI_SCK        (SPI_SS4 ? SPI_SCK : SD_SCK),
  ...
);

and on mist module input
...
input         SPI_DO_IN,
...

near

always@(posedge SPI_SCK, posedge SPI_SS4) begin : SPI_DIRECT_RECEIVER

in place of:
  sbuf2 <= { sbuf2[5:0], SPI_DO };
substitute:
  sbuf2 <= { sbuf2[5:0], SPI_DO_IN };

and in place of
  data_w2 <= {sbuf2, SPI_DO};
substitute:
  data_w2 <= {sbuf2, SPI_DO_IN};
