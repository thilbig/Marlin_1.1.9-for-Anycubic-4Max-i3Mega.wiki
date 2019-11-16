# PID tuning
## PID tuning / calibration is necessary when you have issues with too low or flactuating temperatures
### PID tuning for PLA (extruder: 210°C / heatbed: 60°C)
* `M106` - turn on the parts cooling fan
* `M303 E0 S210 C15 U1` - start extruder auto PID tuning
* take a coffee or beer until it finished
* `M303 E-1 S60 C6 U1` - start heatbed PID tuning
* take a coffee or beer until it finished
* `M500` - save the PID tuning to eeprom
* `M106 S0` - turn off the parts cooling fan