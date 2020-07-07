## Animation Info
[![Repetitive](https://img.shields.io/badge/-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Quality|Usage|Default|
|:-:|:-:|:-:|
|name|Smooth Chase||
|abbr|SCH||
|repetitive|true||
|minimum colors|1||
|unlimited colors|false||
|center|NOTUSED||
|delay|USED|50|
|direction|USED||
|distance|NOTUSED||
|spacing|NOTUSED||

## Description
Each pixel is set to its respective color in `pCols[0]`.
Then, if the direction is `Direction.FORWARD`, each pixel is setto `pCols[0][i + 1]`, then `pCols[0][i + 2]`, etc. to createthe illusion that the animation is 'moving'.
If the direction is `Direction.BACKWARD`, the same happens butwith indices `i`, `i-1`, `i-2`, etc.
Works best with a ColorContainer with multiple colors.
## [Animation Signature](Animation-Signatures)
![Smooth Chase Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/smooth_chase.png)
