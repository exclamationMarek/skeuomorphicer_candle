# Custom Skeuomorphicer Candle
PCB with extra footprints and test points for when you want to experiment with a skeuomorphicer candle

# Overview
![](../images/custom_overview.jpg)

# UNTESTED!
As of writing, this PCB design is NOT TESTED. It might be all wrong.

# Configuration light bulb + optional LEDs with voltage regulator
* Populate 100k NTC
* Use 2x33R for heating resistors R2 and R3
* Populate R1 threshold resistor with 10k
* Populate the NMOS (SI2302 or similar)
* Use the 5V output version of the ETA1061 boost converter. Mind the pin 1 location!
* Populate its 2x 4.7uF capacitors and 2.2uH inductor
* Populate a 3V tungsten mini light bulb on the back of the PCB - top two pads
* Leave the "skip bulb" jumper on the front open
* Provide 2.0-5.1V into BAT+ (for example: 2xAA, 3xAA, 1xLi-ion or USB 5V)
* If the bulb turns off by itself, increase the value of R1
* If the bulb is too difficult to blow out, decrease the value of R1
* When adjusting R1, you can monitor the transistor gate voltage using the test pad
* (optionally) populate the 2x LEDs and the 2x LED current setting resistors
* The footprint for the (optional) LED is 2835, but you can also fit a 1206 or 0805 or even 0603 if you try hard enough
* You can adjust the brightness of the bulb by adjusting R2 and R3, but that requires re-tuning R1 afterwards
* You can adjust the brightness of the (optional) LEDs freely, as their heat is not used to control the candle

# Minimal configuration
* The [minimal configuration](../Skeuomorphic_candle_minimal) can be implemented on this PCB
* Follow the assembly instruction from the [minimal configuration](../Skeuomorphic_candle_minimal)
* Attach the batteries to the VCC pin (instead of BAT+)
* Leave the "skip bulb" jumper open

# Planned improvements
* Add a resistor between top of R1 and GATE, so that a BJT can be used instead, and its base current can be tuned with the new resistor. This may allow for a smoother transition between off and on