**Software**

The project consist of 4 different software components. The main software is the AVR based firmware and the second is a bootloader that lives on the cartridge for firmware updates. The firmware does the housekeeping for the rom upload and SNES controlling. There is a SNES based loader client compressed in the AVR firmware that visualize the upload process. When the cartridge is inserted and the SNES is powered up, the loader will pop up and wait for a rom to be uploaded. The last component is the upload client that runs on the pc side to upload the rom.

**How to set up and use the upload client**

We mainly use [ucon64](http://ucon64.sourceforge.net/) as the upload tool for the Quickdev16. Since version 2.0.1 [ucon64](http://ucon64.sourceforge.net/) has official Quickdev16 support. You can easily build it form source for OS X and Linux. Or just grab the [binary downloads](http://ucon64.sourceforge.net/#ucon64). Its recommend for windows users to use the binary version from the ucon64 website.

Plug the Quickdev16 into the SNES and power it on. Connect the Quickdev16 via an USB mini cable to your computer. After a couple of seconds you should see a new USB device. On Windows 32-bit systems you need to install this [INF](https://raw.githubusercontent.com/optixx/quickdev16/master/files/ucon/quickdev16.inf) and on 64-bit system this [CAT](https://raw.githubusercontent.com/optixx/quickdev16/master/files/ucon/quickdev16_x64.cat) file so that the Quickdev V-USB based gets recognized by the system.

On Linux `lsusb` should show something like this

```
Bus 020 Device 008: ID 16c0:05dd 16c0 QUICKDEV16
```

On OS X `system_profiler SPUSBDataType` hould show something like this

```
            QUICKDEV16:

              Product ID: 0x05dd
              Vendor ID: 0x16c0
              Version: 1.00
              Speed: Up to 1.5 Mb/sec
              Manufacturer: optixx.org
              Location ID: 0x14520000 / 8
              Current Available (mA): 500
              Current Required (mA): Unknown (Device has not been configured)
```


Once the the device is active you can use ucon64 to upload your rom.


```
ucon64 -xqd16 rom.smc
```


![](https://raw.githubusercontent.com/optixx/quickdev16/master/files/images/ucon64_upload.png)