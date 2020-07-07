## Animation Info
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Quality|Usage|Default|
|:-:|:-:|:-:|
|name|Sparkle||
|abbr|SPK||
|repetitive|true||
|minimum colors|1||
|unlimited colors|false||
|center|NOTUSED||
|delay|USED|50|
|direction|NOTUSED||
|distance|NOTUSED||
|spacing|NOTUSED||

## Description
Each LED is changed to `pCols[0]` for delay millisecondsbefore reverting to its prolonged color.
A separate thread is created for each pixel.
Each thread waits up to `delay * 100` milliseconds beforesparkling its pixel.
## [Animation Signature](Animation-Signatures)
![Sparkle Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/merge_sort_sequential.png)
