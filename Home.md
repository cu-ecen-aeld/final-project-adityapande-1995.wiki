# Infrared Data Transmission

# Overview
For the final project, we will be creating an infrared (IR) data transmission link on the Raspberry Pi 3 and 4. The setup will consist of a single transmitter and a single receiver using IR LED's and supporting circuitry. In one implementation, we will show Morse Code transmission between two different Raspberry Pi's. In another, we will show a file transfer in a loopback configuration on a single Raspberry Pi.

In order to transmit data, the IR emitter needs to modulate a digital signal at approximately 38 kHz. To accomplish this, we will use the Raspberry Pi's Pulse Width Modulator (PWM) hardware. We will also implement data transfer applications to send Morse Code and transfer raw bytes using specific timing on high and low transitions to identify logic 0's and 1's.

The receiver will decode the resulting Morse Code / bits by listening for edge transitions and referencing the system's clock to identify logic 1's and 0's.

### Block Diagram
#### Two Raspberry Pi's Transmission - Morse Code
The configuration below will be used to show Morse Code transmission with a single transmitting Raspberry Pi and a single receiving Raspberry Pi.

[[block_diagram.png]]
#### Loopback Transmission - File Transfer
The configuration below will be used to show file transfer loopback transmission with a single Raspberry Pi.

[[loopback.png]]

### Implementation progress
The first implementation (sprint 1) involved a loopback implementation without the LEDs and included a clock wire as well with the data wire. This implementation worked well for a clock frequency of maximum 20 Hz. We'll be shifting away from the clock based model to a edge detection model, which will simplify code as well as increase transmission speeds.

We removed the clock based transmission and implemented a interrupt callback based transmission later. This turned out to be more reliable and worked better at higher speeds of transmission. Finally we included the PWM as well for transmission using an IR LED.

# Target Build System
We plan to use Buildroot v2020.02.x to deploy to [Raspberry Pi 4 and Raspberry Pi 3B](https://github.com/cu-ecen-5013/final-project-stevecool2020/branches/all)

# Hardware Platform
Our project plans to support Raspberry Pi 4 and Raspberry Pi 3B hardware utilizing an SD card to load custom buildroot Linux image. In addition to the Linux buildroot image, we will also sideload with our final project package as aesd-assignments package. This is all based off our Assignment 5 buildroot repository.

## Hardware Schematic
Transmitter circuitry is on the left, receiver on the right

[[hardware_schematic.png]]

# Open Source Projects Used
We plan to use the [pigpio](http://abyz.me.uk/rpi/pigpio/) library in C to interact with GPIO pins and the hardware.

# Previously Discussed Content
Utilizing lectures on buildroot, specifically configuration and deployment. We will also be leveraging MONOTONIC system clocks at the physical layer to identify logic 1's and 0's. Lastly, we are leveraging locks to prevent race conditions in the receiver ISR's.

# New Content
We will be using the concepts of interrupts which were discussed in lectures but only partially implemented in assignments.

Among topics not covered in the class yet, we'll be developing a Morse Code protocol to transfer data between 2 Raspberry Pis as well as sending raw bytes in a loopback setup on one Raspberry Pi.

# Shared Material
N/A

# Source Code Organization
Buildroot repository will be hosted at [https://github.com/cu-ecen-5013/final-project-stevecool2020](https://github.com/cu-ecen-5013/final-project-stevecool2020)

Application code will be hosted at [https://github.com/cu-ecen-5013/final-project-adityapande-1995](https://github.com/cu-ecen-5013/final-project-adityapande-1995)

# Group Overview
## Team project members:
__Aditya Pande__ - Responsible for build setup and embedded firmware

__Stephen Cool__ - Responsible for hardware design and embedded firmware

# Schedule Page
The project schedule is available [here](https://github.com/cu-ecen-5013/final-project-adityapande-1995/wiki/Final-Project-Schedule).

# Student Demo Videos
[Steve's Demo Video](https://github.com/cu-ecen-5013/final-project-adityapande-1995/wiki/Steve's-Final-Demo-Video-Outline)

[Aditya's Demo Video](https://github.com/cu-ecen-5013/final-project-adityapande-1995/wiki/Aditya's-Final-Project-Video)

# Future Work
* Fix application hanging due to pigpio library [#23](https://github.com/cu-ecen-5013/final-project-adityapande-1995/issues/23)