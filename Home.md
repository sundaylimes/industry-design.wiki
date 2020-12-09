# Welcome to the Team 10 Industry Design Wiki!

## Electronic Hot-and Cold Game 

## Executive Summary & Concept of Operations:

Our project consists of two components: a tracker, and a tag. Together, these devices facilitate an electronic version of the classic “Hot and Cold” game. Minimally, two people are required to play. The designated “hider” starts the game by placing the tag in an unknown location within one hundred feet of the seeker(s). The objective of the game is then for the seeker(s) to determine the location of the hidden tag using visual and auditory feedback from the tracker within five minutes. If there is more than one seeker, then the first seeker to find the tag wins the game. Additional game modes may be included, such as a race mode and a timed mode.


## Brief Market Analysis:

The main competitors that our proposed product faces are other electronic game manufacturers and game app development companies. Our product differs from preexisting electronic and cloud-based hide-and-seek games, such as Pokemon Go and Geocaching in that it does not require a proprietary device such as a smartphone, or a subscription to a cellular data plan. 

Other electronic “Hot and Cold” games are offered in the market, such as those offered by the company MicroFox. However, these products are kits that require amateur radio knowledge and self-assembly. Our game comes assembled and requires no technical know-how, so it is welcoming to all demographics. 

Our product should be accessible to people who are either hard of hearing or hard of sight in that it should offer both visual and auditory feedback through the use of LEDs and a speaker. Additionally, such feedback is fun for and attractive to children. 

The product should sell for about $35. If ever put into mass production, that cost should more than cover the cost of components and development. 

## Project Requirements:

<p align="center">
  <img src="https://i.postimg.cc/qqtnz9GP/Screenshot-2020-12-03-032008.png">
</p>

v.3 3 December 2020

## Basic System Architecture:

<p align="center">
  <img src="https://i.postimg.cc/bv6YLShT/UML-Model.png">
</p>

### L0 Block Diagram 
<p align="center">
  <img src="https://i.postimg.cc/02D9hZYR/Physical-Model.jpg">
</p>

### L1 Block Diagram

[![L1-Block-Diagram.png](https://i.postimg.cc/bNKPMcy6/L1-Block-Diagram.png)](https://postimg.cc/JGcSDFBJ)

## Design Specifications:

### Tracker:

**User Input Buttons:** There are two buttons on the tracker; one for turning the device on and off, and another for toggling the game mode. Depressing both buttons simultaneously puts enters debugging mode.

**Decawave DWM1000:** The tracker will house the Decawave DWM1000 impulse-radio ultra-wideband based ranging transceiver module (actuator). The DWM1000 can run at six different modes of operation to support a variety of distance and accuracy requirements for differing power consumption requirements. Each mode transmits over a different frequency band. As the distance increases and resolution decreases, the frequency of the transmission band decreases in order to conserve power. Depending on the mode of operation, the signal will transmit between the tracker and tag devices somewhere between 3.5GHz and 6.5GHz. The DWM1000 utilizes time-of-flight measurements to calculate and output the distance data to the processor via six standard SPI lines.

**Atmel ATMega328P-AU:** The (processor) for the device is an Atmel ATMega 8-bit, 20MHz, 32KB microcontroller. We are implementing this design with the 32 pin surface mount package, as opposed to the 24-pin dual-in-line package. All 32 pins of the processor are utilized. An external 16MHz ceramic resonator acts as the external clock for the microcontroller.  

The ATMega328P-AU will initialize the mode of the DWM1000, and facilitate it's pairing with the corresponding DWM1000 on the tag device. The processor will be loaded with firmware that determines the correct visual and audio feedback data, which are input into the visual and audio feedback circuits.

**Visual Feedback Circuit:** 12 digital I/O pins from the processor are input into three 4-to-16 line multiplexor chips. Each chip corresponds to the red, green, or blue pin on each of the 16 RGB LEDs. Each of the 4-to-16 decoder pins can only light a single LED at a given time, meaning that a maximum of three LEDs can be lit simultaneously. Our code will strobe through each LED at a minimum frequency of 100Hz to achieve the effect that all desired LEDs are on simultaneously. An additional line from the processor is used to enable all three multiplexor chips.

**Audio Feedback Circuit:** A single pulse-width-modulated (PWM) output pin from the processor is input into the audio feedback circuit. The frequency of the PWM signal corresponds to the calculated frequency, which is inversely proportional to the distance calculated between the two devices. The audio feedback circuit smooths and amplifies the signal, which is output to a 32Ω speaker.

### Tag:

**User Input Buttons:** A single button on the tag turns the device on or off. 

**Decawave DWM1000:** The tag will house a DWM1000, which receives the signal from the primary device and transmits it back.

**Atmel ATMega328P-AU:** The sole purpose of the ATMega328 processor here is to initialize the Decawave DWM1000 and pair it to the corresponding chip on the tracker. 

The tracker and tag are both powered by a rechargeable 600mA 3.7V lithium-ion battery. 

## Saftety Considerations:

Whenever data is transmitted, it is important to follow FCC official guidelines. The Citizen's Band (CB) may be used for low-frequency transmission and the Amateur ISM band at 2.4GHz for transmissions under 3 Watts. Our board utilizes a pre-built, pre-certified transceiver module, which is in accordance with FCC guidelines. 

