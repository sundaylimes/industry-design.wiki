## Electronic Hot and Cold Game Sound Feedback Prototype

[![](http://img.youtube.com/vi/kUHr3IJ_by8/0.jpg)](http://www.youtube.com/watch?v=kUHr3IJ_by8 "")

[click thumbnail to redirect to the video]

This is the current sound output when calculating the frequency based on the raw distance data as calculated by the Decawave DWM1000 transceiver module. 
For now, the frequency of the sound output decreases as distance increases, as the code is currently setting the frequency to be proportional to the calculated distance. The code will soon be updated to set the frequency to be inversely proportional to the distance, such that the frequency decreases as the distance between the two chips increases.

One point of concern is that the DWM chips are getting quite hot

## Electronic Hot and Cold Game LED Sequencing Prototype

[![](http://img.youtube.com/vi/6nqSNoCnll0/0.jpg)](http://www.youtube.com/watch?v=6nqSNoCnll0 "")

[click thumbnail to redirect to the video]

We have the full 16 combination sequence from the decoder truth table as it is from the datasheet for the decoder. The code uses the [row] index to call each 4 pin combination in sequence. The index is running with a basic timer to control the speed. This is as much as we can implement without having the desired decoder chips to test with.

## Initial Electronic Hot and Cold Game LED Sequencing Prototype Breadboard Setup

[![image0.jpg](https://i.postimg.cc/x16qLLYy/image0.jpg)](https://postimg.cc/Bj1q0LjX)