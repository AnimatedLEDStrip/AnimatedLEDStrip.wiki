## [Animation Info](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-animation-info/index.html)
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive-vs-Radial)
[![Radial](https://img.shields.io/badge/-radial-yellow.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|center|Optional|`numLEDs` / 2|
|delay|Optional|30|
|distance|Optional|Until Ends of Strip/Section|

## Description
Starts two Meteor animations running in opposite directions from `center`, stopping after traveling `distance` or at the end of the strip/section, whichever comes first.
Does not wait for the Meteor animations to be complete before returning, giving a ripple-like appearance when run continuously.

## [Animation Signature](Animation-Signatures)
![Ripple Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/ripple.png)