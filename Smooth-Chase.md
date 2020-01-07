## [Animation Info](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-animation-info/index.html)
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive-vs-Radial)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colors|1*|
|delay|Optional|50|
|direction|Required|

*Preferably a ColorContainer with multiple colors

## Description
Each pixel is set to its respective color in `pCols[0]`.
Then, if the direction is [Direction].`FORWARD`, each pixel is set to `pCols[0][i + 1]`, then `pCols[0][i + 2]`, etc. to create the illusion that the animation is 'moving'.
If the direction is [Direction].`BACKWARD`, the same happens but with indices `i`, `i-1`, `i-2`, etc.

## [Animation Signature](Animation-Signatures)
![Smooth Chase Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/smooth_chase.png)