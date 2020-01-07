## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/%20-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|delay|Optional|5|

## Description
Pixel 'bounces' back and forth, leaving behind a pixel set from `pCols[0]` at each end like [Stack](Stack), eventually ending in the middle.
Note that this animation has a quadratic time complexity, meaning it gets very long very quickly.

## [Animation Signature](Animation-Signatures)
![Bounce to Color Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/bounce_to_color.png)