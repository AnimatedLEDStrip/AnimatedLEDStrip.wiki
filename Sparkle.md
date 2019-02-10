## [Animation Info](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-animation-info/index.html)
[![AnimatedLEDStrip Supported](https://img.shields.io/badge/AnimatedLEDStrip-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/wiki#animatedledstrip)
[![AnimatedLEDStripNonConcurrent Supported](https://img.shields.io/badge/AnimatedLEDStripNonConcurrent-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/wiki#animatedledstripnonconcurrent)
[![Repetitive](https://img.shields.io/badge/%20-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|delay|Optional|50|

## Description
Each LED is changed to `color1` for `delay` milliseconds before reverting
to its original color. A separate thread is created for each pixel. Each
thread saves its pixel's original color, then waits for 0-5 seconds
before sparkling its pixel.

## [Animation Signature](Animation-Signatures)
![Sparkle Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/sparkle.png)