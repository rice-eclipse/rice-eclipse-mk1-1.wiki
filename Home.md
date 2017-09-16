## Welcome to the wiki for the Rice Eclipse Mark 1.1 avionics system.

This wiki contains documentation for the projects hardware and software along with specifications and reasoning behind various design decisions.

## Purpose
The avionics system must accomplish the following tasks:
* Remote control of rocket ignition and actuators.
  * A single [[relay |Ignition-System ]] that triggers the igniter.
  * Two or more Ball Valves controlled by [[solenoids | Solenoid Valve]].
* Data Acquisition from various sensors.
  * Four [[load cells | Load Cell] (2kHz) 
  * One pressure transducer [[Pressure Transducer]](2kHz)
  * Several [[thermocouples | Thermocouple]] (50Hz)

## Design
Here is a block diagram of the system:
![block-diagram](https://www.lucidchart.com/publicSegments/view/4a2b4c43-13fd-4954-b052-a44ffcd31e8f/image.png)

Each of the elements of the block diagram has (or will have) a short description of specs and our notes.
Here's a list of the pages from the diagram: 
* [[MCU]] 
* [[ADC]]
* [[Prefiltering]] 
* [[Load Cell]]
* [[Thermocouple]]
* [[Pressure Transducer]]
* [[Solenoid Valve]]
* [[Ignition System]]
* [[Wireless System]]

Each subsystem page also covers its own specifications in greater detail.