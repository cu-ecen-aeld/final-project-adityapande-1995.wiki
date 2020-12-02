# Overview

This page provide's an overview of Stephen Cool's contribution to the AESD Final Project "Infrared Data Transmission"

# Video Outline
See [demo video here](https://drive.google.com/file/d/1pkOCJ4xGH5HERl5Qp8GUkU81uYVZPrQf/view?usp=sharing)

The video demonstrates:
* Demonstration on Raspberry Pi 4
* Setup of buildroot for Raspberry Pi 4
* Explanation of IR circuitry
* Explanation of file transfer code implementation
* Show file transmission

## Challenges
My most difficult challenge when implementing this project were:
* Using the pipgio library - discovered one major bug that caused the application to hang
* Getting buildroot setup for Raspberry Pi 4
* SSH'ing into Raspberry Pi 4
* Debugging on target hardware

## Lessons Learned
The most important topics I learned from this project were:
* IR circuitry and implementation details (e.g. IR receivers are tuned to ~38 kHz center frequency)
* Using Raspberry Pi's GPIO
* Getting buildroot configured for Raspberry Pi 4
* Learning about buildroot's configuration process
* How to use external packages
