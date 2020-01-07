## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|delay|Optional|50|

## Description
Very similar to the Sparkle animation, but the LEDs are not reverted to their prolonged color after the sparkle.
(Their prolonged color is changed as well.)
A separate thread is created for each pixel.
Each thread waits up to 5 seconds before sparkling its pixel.

## [Animation Signature](Animation-Signatures)
![Sparkle to Color Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/sparkle_to_color.png)