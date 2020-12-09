## - - -  - - - - - - - - - - - - Tracker Schematic v.5 19 November 2020 - - - - - - - - - - - - -

[![image.png](https://i.postimg.cc/Hs61qKrN/image.png)](https://postimg.cc/QHKz5fkg)

* Test points stemming from the Decawave DWM1000 and Atmel ATMega328-AU are incorporated.

* Added a pull-up resistor to the reset pin of the Atmel ATMega328-AU. 

* Added 6 pin pinhead "JP3".

* Replaced ceramic resonator with the corresponding available part.

## - - -  - - - - - - - - - - - - Tracker Schematic v.4 18 November 2020 - - - - - - - - - - - - -

#### Power Supply Circuit
[![Screenshot-2020-11-18-040020.jpg](https://i.postimg.cc/90J8HCzg/Screenshot-2020-11-18-040020.jpg)](https://postimg.cc/hQQb9FLV)
#### Processor, Transciever, and Speaker Feedback Circuit
[![Screenshot1.png](https://i.postimg.cc/s2qcCG5X/Screenshot1.png)](https://postimg.cc/GBPYk27w)
#### LED Array Feedback Circuit
[![Screenshot2020-11-18-035858.jpg](https://i.postimg.cc/g01b1y1L/Screenshot2020-11-18-035858.jpg)](https://postimg.cc/DWQNXGv7)

This version of the schematic implements sixteen four-pin RGB LEDs. Each pin of a given LED corresponds to either red, green, or blue light emission, or ground. This increases the number of 4-to-16 decoder chips from one to three; one chip corresponds to either the red, green, or blue pin on each of the sixteen total LEDs. Each of the 4-to-16 decoder pins can only light a single LED at a given time, meaning that a maximum of three LEDs can be lit simultaneously. Our code will strobe through each LED at a minimum frequency of 100Hz to achieve the effect that all desired LEDs are on simultaneously. The LEDs are now active low so that their input current is drawn from the power supply and not through the 4-to-16 decoders. Each decoder chip has a pin tied to high to control the "off" state of the active low LEDs, as there is no default off state on the 4-to-16 decoders. Two additional pins on the processor are dedicated to controlling the 4-to-16 decoder chips.

Because most of the Atmel ATMega382-AU pins are in use, we chose to omit the voltage control functionality on the voltage-frequency control portion of the speaker driving circuit. We justify this with the fact that the LEDs are more attractive than the quality of the sound feedback functionality, and that the quality of the sound functionality saturates at a low threshold due to our decision to use a small, 32Ω speaker. With this new aspect of the design, all of the pins on the Atmel ATMega328-AU are in use. 

At this point, the following tasks are imminent:

* Test points stemming from the Decawave DWM1000 and Atmel ATMega328-AU are not yet incorporated into the new version of the schematic. These will be included in the final revision. 

* Add a 10mH capacitor on the connection to the power and reference power supply pins in the Atmel ATMega328-Au to mitigate any ripple on the line.

* Add a 10mH capacitor to the connection to the power supply pin on the Decawave DWM1000.

* Check trace widths to ensure that they are at least 6 mils wide.

* Add a pull-up resistor to the reset pin of the Atmel ATMega328-AU



## - - - - - - - - - - - - - - - Tracker Schematic v.3 13 November 2020 - - - - - - - - - - - - -

[![Screenshot-2020-11-18-040910.jpg](https://i.postimg.cc/63NY7zSX/Screenshot-2020-11-18-040910.jpg)](https://postimg.cc/GBqkVPd7)

This design implements the use of the Decawave DWM1000 ranger (([datasheet](https://www.decawave.com/sites/default/files/resources/dwm1000-datasheet-v1.3.pdf))) as a solution to the problems introduced by the nRF24L0 2.4 GHz transceiver. The clocking frequency of the nRF24L01 only allows for time-of-flight distance calculation in increments of about 60 feet. The DWM1000 has a higher clocking frequency and is specifically designed for distance calculations. It has various resolution modes, with accuracy down to increments of 10 centimeters.

The speaker circuit has been updated to facilitate both frequency (tonality) and volume control.

The LED circuit is redesigned using the 74HC154D 4-to-16 line decoder/demultiplexer ([datasheet](https://assets.nexperia.com/documents/data-sheet/74HC_HCT154.pdf)), but this is not yet reflected in the schematic.



## - - - - - - - - - - - - - - - Tracker Schematic v.2 28 October 2020 - - - - - - - - - - - - 
[![Screenshot-2020-11-18-041633.jpg](https://i.postimg.cc/Y08HDvgv/Screenshot-2020-11-18-041633.jpg)](https://postimg.cc/Fkf87sTv)


This design implements the use of a single-chip 2.4 GHz transceiver, nRF24L01 ([datasheet](https://www.sparkfun.com/datasheets/Components/nRF24L01_prelim_prod_spec_1_2.pdf)) as a solution to the problems introduced by the third-order bandpass filter. 



## - - - - - - - - - - - - - - - Tracker Schematic v.1 22 October 2020 - - - - - - - - - - - - - 

[![gggggg.jpg](https://i.postimg.cc/Gmm5xMqJ/gggggg.jpg)](https://postimg.cc/dLg6q9ML)

This design implements a passive third-order bandpass filter. The -3dB corner frequencies are at about 2.275GHz and 2.51GHz for a bandwidth of about 0.235GHz. Although the filter does achieve the desired peak at 2.4GHz, the system is extremely sensitive to component value changes. The order of magnitude of the inductor L2 directly alters the value of the Q point. As the order of magnitude of the value of L2 decreases, the Q point increases. At that point, the center frequency becomes unreasonably sensitive to the value for the capacitor, C1. The effect of the capacitor's component value is not within the tolerance of actual components.


#### Passive Third Order 2.4GHz Bandpass Filter LTSpice Simulation

[![cccccc.png](https://i.postimg.cc/MpLdbzcq/cccccc.png)](https://postimg.cc/4Yz6XkbS)