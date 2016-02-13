**Get current stable firmware**

You can download the current AVR firmware [here](https://github.com/optixx/quickdev16/blob/master/files/firmware/main.hex)

**Build firmware**

You can build it from source with a normal [avr gcc](http://www.mikrocontroller.net/articles/AVR-GCC) toolchain, [libc](http://www.nongnu.org/avr-libc/) and [avrdude](http://www.nongnu.org/avrdude/). All the other dependencies are included in the git repos. The firmware uses the [vusb](http://www.obdev.at/products/vusb/index.html) library for the USB communication. So you need to have libusb installed on your computer to get things working. To flash a new firmware version, you can use the same USB connection as for the normal upload process. You can build the firmware like this:

```
git clone git://github.com/optixx/quickdev16.git
cd quickdev/avr/usbload
make all
```


**Flash firmware**


First you need to enable the firmware upload function on the hardware. You need to carefully shorten the two "btldr en" pads on the backside of the Quickdev16 PCB. 
To enable the firmware update mode on the Quickdev,  just press the reset button on the PCB. Now the bootloader is active as you can see by the led flashing at ~1hz. You have to flash the firmware within the next 20 seconds:

```
avrdude -c usbasp -p atmega644 -U flash:w:main.hex:i
```
