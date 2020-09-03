Thanks to Andy Wilson for providing a number of the details required to do this.

# Install
## Mac-Specific Instructions
  * This assumes you know how to use your Mac beyond the GUI mode of clicking icons.  You may need to learn about using the terminal application for typing commands to the operating system before you start (see next bullet).
  * This assumes you know about the Mac terminal (which is built in).  It is an application in the "Utilities" section of your "Applications" area.  It will provide an interactive terminal you can type commands into.  
  * If you don't have brew on your mac already you will you will need to install it.  Brew is a package manager which simplifies installing outside packages on your Mac.  If you don't have it, the webpage `brew.sh` has a good introduction on how to add brew to your machine.  It is a one-liner to install.  You type the commands they give in the above webpage into a terminal window.
  * Once you have brew on your Mac, do: `brew install openocd` to install openocd (you type that command into the Mac terminal prompt as well).

## Linux-Specific Instructions
If on Linux you only need to do: `sudo apt install openocd` (which you type into a shell window).

## Continuing On After the Above
Put the following into a file in the directory you want to be working in.   Call the file `7series.cfg`.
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
1. First, you will need a bitfile.  There are some on the 220 Lab Web Page you could use for this.  For example, in Lab 1 on that page, there is a bitfile provided that you use for one of the experiments.  You could grab that and put it into your directory (only works if you are using a Basys3 board).
1. Change the bitfile name at the bottom of the .cfg file to match your bitfile name you wrote in the step above.
1. Run `openocd -f 7series.cfg`.  If the "Done" LED on the board goes on, it worked.  If not, it didn't.  However, even ifthe bitfile didn't program correctly, the feedback from 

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



