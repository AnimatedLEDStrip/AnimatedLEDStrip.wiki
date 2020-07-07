## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive)

|Quality|Usage|Default|
|:-:|:-:|:-:|
|name|Sparkle to Color||
|abbr|STC||
|repetitive|false||
|minimum colors|1||
|unlimited colors|false||
|center|NOTUSED||
|delay|USED|50|
|direction|NOTUSED||
|distance|NOTUSED||
|spacing|NOTUSED||

## Description
Similar to the [Sparkle](Sparkle) animation, but theLEDs are not reverted to their prolonged color afterthe sparkle.
(Their prolonged color is changed as well.)
A separate thread is created for each pixel.
Each thread waits up to `delay * 100` seconds before sparklingits pixel.
## [Animation Signature](Animation-Signatures)
![Sparkle to Color Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/sparkle_to_color.png)
