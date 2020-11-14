# Tracker Schematic v.3 13 November 2020

![image](https://user-images.githubusercontent.com/64668053/99158923-dbcf3980-268c-11eb-85a0-ca1a4895d94e.png)

This design implements the use of the Decawave DWM1000 (([datasheet](https://www.decawave.com/sites/default/files/resources/dwm1000-datasheet-v1.3.pdf))) as a solution to the problems introduced by the nRF24L0 2.4 GHz transceiver. The clocking frequency of the nRF24L01 only allows for distance calculation in increments of about 60 feet. The DWM1000 has a higher clocking frequency and is specifically designed for distance calculations. It has various resolution modes down to increments of 10 centimeters.

The speaker circuit has been updated.

The LED circuit has recently been redesigned using the 74HC154D 4-to-16 line decoder/demultiplexer ([datasheet](https://assets.nexperia.com/documents/data-sheet/74HC_HCT154.pdf)), but this is not yet reflected in the schematic.

# Tracker Schematic v.2 02 November 2020

![](https://i.postimg.cc/FRRG9NV8/Tracker-V1.png)


This design implements the use of a single-chip 2.4 GHz transceiver, nRF24L01 ([datasheet](https://www.sparkfun.com/datasheets/Components/nRF24L01_prelim_prod_spec_1_2.pdf)) as a solution to the problems introduced by the third-order bandpass filter. 

# Tracker Schematic v.1 28 October 2020

![](https://i.postimg.cc/FRRG9NV8/Tracker-V1.png)

This design implements a passive third-order bandpass filter. The -3dB corner frequencies are at about 2.275GHz and 2.51GHz for a bandwidth of about 0.235GHz. Although the filter does achieve the desired peak at 2.4GHz, the system is extremely sensitive to component value changes. The order of magnitude of the inductor L2 directly alters the value of the Q point. As the order of magnitude of the value of L2 decreases, the Q point increases. At that point, the center frequency becomes unreasonably sensitive to the value for the capacitor, C1. The effect of the capacitor's component value is not within the tolerance of actual components.