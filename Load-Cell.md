The load cell that the structures team has chosen is [[this | https://www.phidgets.com/?tier=3&catid=9&pcid=7&prodid=229]] 100kg S load cell from Phidgets for the axial (main thrust) load cell and the side-load cells. The load cell has a response voltage at full load of 2.5 mv/V.

The rating for the load cell is much higher than the expected force on the sides, but using the S load cell is quite convenient so it is necessary to have a gain of about 40-50dB for these.

The ADC has a 3.3V reference, and the load cell will be driven with a 10V excitation and then shifted down to a common-mode voltage of 1.65V for sampling.

All load cells have significant variance in their response voltage so **it is critical that the design have configurable gain.** Ideally the zero-level would be configurable too, but this is not critical. This will most likely be implemented using a screw-potentiometer that is in a protected part of the box that is used to tweak the gain.

The amplifier that the system uses is the [[THS4521|http://www.ti.com/lit/ds/symlink/ths4521.pdf]], which is a differential rail-rail op amp that supports a single sided supply and has a maximum gain of 51dB at 1kHz. A small negative supply is suggested, which is supplied by the [[LM7705 | http://www.ti.com/lit/ds/symlink/lm7705.pdf]] (A 5V to -0.23V) regulator for providing a negative rail for improving performance in rail-rail op amps. This op amp provides substantial gain with low noise, which is perfect for sampling the load cells.