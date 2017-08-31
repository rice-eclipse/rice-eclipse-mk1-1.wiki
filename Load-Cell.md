The load cell that the structures team has chosen is [[this | https://www.phidgets.com/?tier=3&catid=9&pcid=7&prodid=231]] S load cell from Phidgets for the axial (main thrust) load cell. The load cell has a response voltage at full load of ? mv/V (this must be determined once the team receives a testing unit for the load cell, but it is probably about 2 or 3mV/V). 

The same load cell was originally chosen for the side load cells as well. Notably the rating for the load cell is much higher than the expected force on the sides, so the structures team has been contacted about changing this possible issue as the Avionics team did not immediately notice the problem. 

The ADC has a 3.3V reference, and the load cell will be driven with a 10V excitation and then shifted down to a common-mode voltage of 1.65V for sampling. This gives a full-excitation load of 1.65V +/- G*10*(?/2 mV). where G is the gain of the load amplifier.

**Additionally it is critical that the design have configurable gain.** Ideally the zero-level would be configurable too, but this is not critical.

The amplifier that the system uses is the [[THS4531|http://www.ti.com/lit/ds/symlink/ths4531.pdf]], which is a differential rail-rail op amp that supports a single sided supply. A small negative supply is suggested, which is supplied by the [[LM7705 | http://www.ti.com/lit/ds/symlink/lm7705.pdf]] (A 5V to -0.23V) regulator for providing a negative rail for improving performance in rail-rail op amps. This op amp provides substantial gain with low noise, which is perfect for sampling the load cells.   