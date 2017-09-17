The ignition system consists of a separate ignition battery that is controlled through a relay switched on and off by the RPI GPIO pins. The following is a circuit diagram for the ignition system.

[[https://user-images.githubusercontent.com/16768961/30515213-620911e8-9ae9-11e7-97f8-bdc53269b9d0.PNG]]

There are three ignition switches that must be used to arm the rocket. A key-switch, an emergency button and an arm switch. Once all three are on, an alarm (taking about 10mA) will sound, signalling that the rocket is armed. At that point, a 12V control signal provided by the ignition driver will trigger the relay and allow the igniter to burn. 

To drive the relay the team has decided to use [[a small N Channel MOSFET | https://www.digikey.com/product-detail/en/toshiba-semiconductor-and-storage/T2N7002AK,LM/T2N7002AKLMCT-ND/5298039]]. The current specification is sufficient and has been tested.