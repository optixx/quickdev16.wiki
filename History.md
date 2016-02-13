**Proof Of Concept**

One sunday afternoon we started playing with the idea of running a SNES rom from an SRAM. First we built a little rom dumper pcb and test software to verify the our address counter logic we needed to use to spare address lines. Otherwise we would have never managed to use an AVR, which lags that kind of number of IOs such a projects needs. We started with using an STK500 to host the cpu which was attached to a breadboard holding on 512KB SRAM and the counters for the memory addressing. On the SNES side we plugged a multigame adapter into the SNES to piggyback a CIC circuit and re-routed the address and data lines to the breadboard. That was a real mess of wires...We wrote a little SNES rom, displaying a Mario sprite. Uploaded the rom file and used an actual hardware switch to give controll about the buses from AVR to the snes.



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
