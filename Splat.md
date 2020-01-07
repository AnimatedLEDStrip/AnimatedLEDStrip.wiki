## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive-vs-Radial)
[![Radial](https://img.shields.io/badge/-radial-yellow.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1|
|center|Optional|`numLEDs` / 2|
|delay|Optional|30|
|distance|Optional|Until Ends of Strip|

## Description
Similar to a [Ripple](Ripple) but the pixels don't fade back.
Runs two Wipe animations in opposite directions starting from `center`, stopping after traveling `distance` or at the end of the strip/section, whichever comes first.

## [Animation Signature](Animation-Signatures)
Shown is a Splat animation with center and distance set, followed by a Splat animation with defaults.

![Splat Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/splat.png)