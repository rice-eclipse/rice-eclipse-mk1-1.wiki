## Welcome to the wiki for the Rice Eclipse Mark 1.1 avionics system.

This wiki contains documentation for the projects hardware and software along with specifications and reasoning behind various design decisions.

The wiki is mostly split into the following categories: [[General|General-Design]], [[Hardware]] and [[Software]].

## Purpose
The avionics system must accomplish the following tasks:
* Remote control of rocket ignition and actuators.
  * A single [[relay |Ignition-System ]] that triggers the igniter.
  * Two or more Ball Valves controlled by [[solenoids | Solenoid Valve]].
* Data Acquisition from various sensors.
  * Four [[load cells | Load Cell] (2kHz) 
  * One pressure transducer [[Pressure Transducer]](2kHz)
  * Several [[thermocouples | Thermocouple]] (50Hz)
