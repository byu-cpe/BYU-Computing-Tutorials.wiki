Thanks to Andy Wilson for providing a number of the details required to do this.

# Install
1. If on a Mac do: `brew install openocd`
1. If on Linux do: `sudo apt install openocd`
1. Put the following file into your directory:
```
# File: 7series.cfg
interface ftdi
ftdi_device_desc "Digilent USB Device"
ftdi_vid_pid 0x0403 0x6010
# channel 1 does not have any functionality
ftdi_channel 0
# just TCK TDI TDO TMS, no reset
ftdi_layout_init 0x0088 0x008b
reset_config none
adapter_khz 10000

source [find cpld/xilinx-xc7.cfg]
source [find cpld/jtagspi.cfg]
init

puts [irscan xc7.tap 0x09]
puts [drscan xc7.tap 32 0]  

puts "Programming FPGA..."
pld load 0 stopwatch_top.bit
exit
```

## Programming the FPGA
1. Change the bitfile name at the bottom of the .cfg file to match your bitfile name.
1. Run `openocd -f 7series.cfg`.  If the "Done" LED on the board goes on, it worked.  If not, it didn't.

## Other
This will work with parts that use the same JTAG setup as these boards but not necessarily for others.  For example, it has been tested on an Arty board, a Basys3 board, and a NEXYS4 DDR board.  It will not work with a Pynq board due to a different setup.

## Alternate, More Flexible Way To Program Board
Rather than have to hard code the name of your bitfile into the 7series.cfg file, you can use an environment variable to point to the bitfile.
1. Put this into your directory:
```
# File: 7series.cfg
interface ftdi
ftdi_device_desc "Digilent USB Device"
ftdi_vid_pid 0x0403 0x6010
# channel 1 does not have any functionality
ftdi_channel 0
# just TCK TDI TDO TMS, no reset
ftdi_layout_init 0x0088 0x008b
reset_config none
adapter_khz 10000

source [find cpld/xilinx-xc7.cfg]
source [find cpld/jtagspi.cfg]
init

puts [irscan xc7.tap 0x09]
puts [drscan xc7.tap 32 0]  

puts "Programming FPGA..."
pld load 0 ${::env(BITSTREAM)}
exit
```
1. Now, set the environment variable called `BITSTREAM` to be the name of your .bit file: 
```export BITSTREAM=stopwatch_top.bit```
1. Program the board as above.



