## Animation Info
[![Non-Repetitive](https://img.shields.io/badge/-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive)

|Quality|Usage|Default|
|:-:|:-:|:-:|
|name|Bounce to Color||
|abbr|BTC||
|repetitive|false||
|minimum colors|1||
|unlimited colors|false||
|center|NOTUSED||
|delay|USED|5|
|direction|NOTUSED||
|distance|NOTUSED||
|spacing|NOTUSED||

## Description
Pixel 'bounces' back and forth, leaving behind a pixelset from `pCols[0]` at each end like [Stack](Stack), eventuallyending in the middle.
Note that this animation has a quadratic time complexity,meaning it gets very long very quickly.
## [Animation Signature](Animation-Signatures)
![Bounce to Color Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/bounce_to_color.png)
