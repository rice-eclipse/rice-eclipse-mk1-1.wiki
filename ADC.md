The sampling system has the following specifications:
* 2Khz sampling rate for at least 5 inputs. More is preferred.
* Single side supply required.
* Support for many single channel inputs for thermocouples.
* 3.3V logic level (as the raspberry pi has 3.3V logic levels as well).
* SPI communications preferred.
* Differential and single channel inputs.
* At least 10 bit, but 12 bit is preferred.
* Unsure about noise and non-linearity specifications.

To meet these specifications the system uses the [[MCP3208-BI|http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf]] for sampling all signals. There will be two separate units, one for sampling the amplified load cells and another for handling the rest of the signals. Communication is over SPI bus. This is an SAR adc, so it supports even faster sampling if need be. It is not yet certain if there is an option for Direct Memory Access (DMA) with the SPI driver, which limits the ability of the system to perform far beyond the given specification.