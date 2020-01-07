# AnimatedLEDStrip

## History
The AnimatedLEDStrip project started as a project for the Software Design class at St. Olaf College in spring 2018.
Originally, it was a [C++ library for Arduinos](https://github.com/AnimatedLEDStrip/AnimatedLEDStripCppArduino) that expanded on the well-known [FastLED](https://github.com/FastLED/FastLED) library.
That fall, for the Parallel and Distributed Computing class, the project was ported to Kotlin and Raspberry Pis and incorporated multithreading.
It was later expanded to support multiple platforms.

## Overview

### [AnimatedLEDStrip](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds/-animated-l-e-d-strip/index.html)
Handles running animations.
Allowing concurrency adds many more possibilities for animations and allows multiple animations to be run in parallel on the same strip.
Animations such as Pixel Marathon, Stack Overflow, Ripple, etc. would not be possible without concurrency.

### [LEDStrip](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds/-l-e-d-strip/index.html)
Handles sending data to the LEDs.
Uses mutexes to prevent pixels from being changed by multiple animations simultaneously.

### [AnimationData](Running-an-Animation)
Structures how animations are called by defining a way to set parameters such as animation, colors, delay, etc.

### [ColorContainer](Using-ColorContainers)
A structure for holding a set of colors for the whole LED strip.

### [StripInfo](https://github.com/AnimatedLEDStrip/AnimatedLEDStripServer/wiki/Device-Libraries#stripinfo)
A structure for setting properties for creating the LED strip such as number of LEDs, pin, among others.