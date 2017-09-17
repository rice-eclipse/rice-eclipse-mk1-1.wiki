The avionics system uses K-Type thermocouples with [[this|https://www.adafruit.com/product/1778?gclid=CJDBvL-j6s8CFQEzaQodJ3wBlQ]] breakout board amplifier. When used with a 3.3V supply the amplifier supports a maximum of 400&deg;C, which is more than enough and allows for directly feeding the signal into the ADC.

This signal should still be anti aliased as described in [[Prefiltering]]. The sample rate specified is around 10 to 50Hz depending on convenience. Temperature data cannot change particularly quickly due to thermal inertia, which allows for slow sampling.

If noise seems to be a problem, oversampling the signal above the anti-aliasing cutoff frequency (and high frequency rejection from thermal inertia) allows for further rejection of noise.