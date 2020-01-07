## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|delay|Optional|10|
|direction|Required|

## Description
Pixels are run from one end of the strip/section to the other, 'stacking' up.
Each pixel has to travel a shorter distance than the last.
Note that this animation has a quadratic time complexity, meaning it gets very long very quickly.

## [Animation Signature](Animation-Signatures)
![Stack Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/stack.png)