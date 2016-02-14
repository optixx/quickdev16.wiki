**The Idea**

One sunday afternoon we started playing with the idea building a developer cartridge for the SNES. The basic idea was to upload the rom image to an SRAM and connect the SRAM to the SNES address and data bus. 
 
To understand of how the SNES workds we started with building a rom dumper. We actually used a self build FTDI based JTAG adapter that was lying around.  Connected  the 8 bit port A of the FTDI to the data bus of the ROM and used the port B to drive a counter. 

![Dumper](http://farm4.static.flickr.com/3469/3889011447_55b5c1d05b_m.jpg)

At the same time we did some research what kind of cartridges were used in the wild for the SNES. To get an better idea how addressing of the different cartridges worked.
So we ordered a couple of SNES games on ebay and analysed the [PCBs](https://github.com/optixx/quickdev16/wiki/Cartridges) 


**Proof Of Concept**

Next step would be to run a small rom image from a single SRAM chip. We figured that we need an address counter logic to save IOs. Otherwise we would have never managed to use an AVR, which lags that kind of number of IOs  for such a projects.
We started with using an STK500 to host the cpu which was attached to a breadboard holding on 512KB SRAM and the counters for the memory addressing. On the SNES side we plugged a multigame adapter into the SNES to piggyback a CIC circuit and re-routed the address and data lines to the breadboard. That was a real mess of wires...We wrote a little SNES rom, displaying a Mario sprite. Uploaded the rom file and used an actual hardware switch to give controll about the buses from AVR to the snes.



<a href="http://www.flickr.com/photos/42153022@N05/3889804122/"><img src="http://farm3.static.flickr.com/2570/3889804122_608d839788_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889009345/"><img src="http://farm4.static.flickr.com/3509/3889009345_f53ea524af_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889805328/"><img src="http://farm4.static.flickr.com/3481/3889805328_20a957c78f_m.jpg" /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889010533/"><img src="http://farm3.static.flickr.com/2535/3889010533_1d4fcfa9b2_m.jpg" /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889008689/"><img src="http://farm3.static.flickr.com/2503/3889008689_f57c2dc80d_m.jpg" /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889806122/"><img src="http://farm3.static.flickr.com/2428/3889806122_b10b47f21e_m.jpg" /></a>


**Prototype PCB**

PCB prototype was produced by [pcbpool](http://pcb-pool.com). Using 32Mbit Sram, AVR 644 and a FTDI for a debug console.

<a href="http://www.flickr.com/photos/42153022@N05/3889016555/"><img src="http://farm3.static.flickr.com/2556/3889016555_ec63a28aa3_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889014357/"><img src="http://farm3.static.flickr.com/2540/3889014357_9ace13a4a5_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889808360/"><img src="http://farm3.static.flickr.com/2643/3889808360_7c662bdd0c_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889807788/"><img src="http://farm4.static.flickr.com/3481/3889807788_0c40cae330_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3936696984/"><img src="http://farm3.static.flickr.com/2635/3936696984_0f356be271_m.jpg"  /></a>
<a href="http://www.flickr.com/photos/42153022@N05/3889807318/"><img src="http://farm3.static.flickr.com/2572/3889807318_23830e3785_m.jpg"  /></a>
