# Welcome to the Team 10 Industry Design Wiki!

## Electronic Hot-and Cold Game 

### Executive Summary & Concept of Operations:

Our project consists of two components: a tracker, and a tag. Together, these devices facilitate an electronic version of the classic “Hot and Cold” game. Minimally, two people are required to play. The designated “hider” starts the game by placing the tag in an unknown location within one hundred feet of the seeker(s). The objective of the game is then for the seeker(s) to determine the location of the hidden tag using visual and auditory feedback from the tracker within five minutes. If there is more than one seeker, then the first seeker to find the tag wins the game. Additional game modes may be included, such as a race mode and a timed mode.


### Brief Market Analysis:

The main competitors that our proposed product faces are other electronic game manufacturers and game app development companies. Our product differs from preexisting electronic and cloud-based hide-and-seek games, such as Pokemon Go and Geocaching in that it does not require a proprietary device such as a smartphone, or a subscription to a cellular data plan. 

Other electronic “Hot and Cold” games are offered in the market, such as those offered by the company MicroFox. However, these products are kits that require amateur radio knowledge and self-assembly. Our game comes assembled and requires no technical know-how, so it is welcoming to all demographics. 

Our product should be accessible to people who are either hard of hearing or hard of sight in that it should offer both visual and auditory feedback through the use of LEDs and a speaker. Additionally, such feedback is fun for and attractive to children. 

The product should sell for under $25. If ever put into mass production, that cost should more than cover the cost of components and development. 

### Project Requirements:
![](https://i.postimg.cc/PrmgL9x6/Capture.png)

### Basic System Architecture:

![](https://i.postimg.cc/QxHSQj9S/ECE411-Logic-Block-Team10.png)

### Design Specifications:

#### Tracker:

The tracker will have an antenna (sensor) that is compatible with the 2.4GHz frequency band. The signal from the antenna will run through an analog circuit containing a high Q point, bandpass filter which will boost the received signal from the tracker. An ATMega328 processor (processor) will be programmed to process the boosted signal and determine the correct user feedback to output. Either an array of LEDs, a speaker, or both (actuator)  will correspond to the detected signal intensity from the tracker. The tracker may also include a power supply circuit to distribute power to the other active components on the tracker and to maximize the battery life of the device. 

#### Tag:

The tag will contain a circuit that generates and transmits (actuator) approximately a 2.4GHz sinusoidal signal. An oscillator will likely be used to fulfill that purpose. The tag will also be powered with a battery.




