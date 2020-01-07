## Animation Info
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|delay|Optional|50|

## Description
Each LED is changed to `pCols[0]` for delay milliseconds before reverting to its prolonged color.
A separate thread is created for each pixel.
Each thread waits up to 5 seconds before sparkling its pixel.

## [Animation Signature](Animation-Signatures)
![Sparkle Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/sparkle.png)