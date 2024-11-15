# Jtag recovering

## !! WARNING !!
Rev 1 boards use **1.8V** for JTAG interface, while Rev 2 boards use **3.3V**.
The Pico uses 3.3V for its GPIOs.
If you'd like to use this method, you should make sure to resist the voltage in a way that it won't blow the Pluto+ SDR.
If your board uses 3.3V, you will see the 3.3V GPIO labeling on the Pluto+ SDR where you find the JTAG pins. Otherwise you will see "1V8"

## Intro:

If you bricked your Pluto+ SDR you will usually need to unbrick it using a JTAG cable and Vivado.

As I dont want to spend extra money, I have maged to do that with my Raspberry Pico.

## The Setup:

[Download and install Vivado](https://www.xilinx.com/support/download.html) on your computer (in Installer choose Lab Edition)

Download and install [xvcPico from Github](https://github.com/kholia/xvc-pico)
-> From folder firmware download xvcPico.uf2
-> From folder builds download xvcd-pico.zip and extract the files to a folder
-> Hold the Reset button on the Pico when plugging in and copy xvcPico.uf2 to the drive of the Pico (this will install the Firmware for the JTAG)

## Preparations:

On the Github you'll find a description of what the pins on the Pico are mapped to.
You can use a diagram of the Pico's GPIO Pinout to determine where you need to connect them to.

From the description, the Mapping for the Pico is:

- TDI (GPIO16) (Pin 21)
- TDO (GPIO17) (Pin 22)
- GND (Pin 23) (Pin 23)
- TCK (GPIO18) (Pin 24)
- TMS (GPIO19) (Pin 25)

On the Pluto+ SDR you will find the labeling of where to connect the ports to on the board itself.
You will find it on the left of the Jumper (near the Power USB connector).
The pins are the left row. (Basicly you connect GND to the lowest left pin, and then you start with GPIO21 to the second lowest left pin up to the second highest left pin.)

Now the Pins are connected and the Pico is flashed, lets move on.

## Start your Vivado application
Then plug in the Pico (if not already) and you should hear the connection sound.
Then start the extracted xvcd-pico.exe file, which acts as a server for the Vivado application to communicate with the Pico.

Now in Vivado you can open the hardware manager, click on auto connect, and right click on that --> Add Xilinx Virtual Cable (XVC)

Now you'll hop over to the official plutosdr firmware page on Github (this is for the Adalm Pluto but works fine) and [download the plutosdr-jtag-bootstrap zip file](https://github.com/analogdevicesinc/plutosdr-fw/releases/tag/v0.39).

From this file, you'll need to extract the run-xsdb.tcl file to a folder you can easily access (e.g. C:\run-xsdb.tcl).

Now in Vivado, you'll find a console on the bottom.
There navigate to your folder, lets assume the file is on D:\files\downloads\test\run-xsdb.tcl

cd D:
cd files
cd downloads
cd test

Now that we're in the folder containing the script, we will execute the script.

Before that, make sure you have set your Jumper to URST-MIO52, then while holding the DFU button run it by executing:

exec xsdb run-xsdb.tcl

You should hear a USB connection sound if successful, you can now let go of the DFU button.

You should find the "USB download gadget" in the Eject USB device list.

Great, you've entered DFU!

Now you will make sure to download and install working firmware, just check the comment below to see how to.

