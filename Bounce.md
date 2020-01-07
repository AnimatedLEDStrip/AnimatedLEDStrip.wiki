## Animation Info
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|delay|Optional|10|

## Description
Similar to Bounce to Color but the pixels at the end of each bounce fade back to their prolonged color after being set from `pCols[0]`.
Note that this animation has a quadratic time complexity, meaning it gets very long very quickly.

## [Animation Signature](Animation-Signatures)
![Bounce Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/bounce.png)