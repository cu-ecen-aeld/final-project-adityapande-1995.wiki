# Overview

This page provide's an overview of Aditya Pande's contribution to the AESD Final Project "Data transfer using Morse code and Infrared LEDs"

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Hardware setup explanation with 2 Raspberry Pis
* Demo of transmission of text using morse code in loopback as well as between 2 pis
* Cleanup and reset, hardware in action

## Challenges
My most difficult challenge when implementing this project were:
* gpioTerminate() bug that hangs the application and the workaround for that
* Hardware integration and troubleshooting without oscillioscope

## Lessons Learned
The most important topics I learned from this project were:
* Tuning performance by using specialized functions in pigpio
* Integrating actual hardware with Raspberry pi, precautions to be taken
* Building for an external package in buildroot


