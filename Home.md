# AnimatedLEDStrip

## History
The AnimatedLEDStrip project started as a project for the Software Design class at St. Olaf College in spring 2018.
Originally, it was a [C++ library for Arduinos](https://github.com/AnimatedLEDStrip/AnimatedLEDStripCppArduino) that expanded on the well-known [FastLED](https://github.com/FastLED/FastLED) library.
That fall, for the Parallel and Distributed Computing class, the project was ported to Kotlin and Raspberry Pis and incorporated multithreading.
It was later expanded to support multiple platforms.

## Overview

### [LEDStrip](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds.stripmanagement/-l-e-d-strip/index.html)

Manages all the managers that communicate with the LED strip, run animations, manage sections of the strip, etc.

### [AnimationToRunParams](Running-an-Animation)

Structures how to specify the parameters for a new animation, such as the animation to run, how many times to run it, and many other parameters, including ones specific to the animation being run.
The parameters in this class are mutable.

### [RunningAnimationParams](Running-an-Animation)

Structure for specifying the parameters used by a currently running animation.
The parameters in this class are immutable.

### [LEDStripRenderer](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds.stripmanagement/-l-e-d-strip-renderer/index.html)

Handles sending data to the LEDs.
A [NativeLEDStrip](https://animatedledstrip.github.io/device-libraries) handles the translation to the hardware-level communication with the strip using device-specific libraries.

### [ColorContainer](Using-ColorContainers)
A structure for holding a set of colors for the whole LED strip.

### [StripInfo](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds.stripmanagement/-strip-info/index.html)
A structure for setting properties for creating the LED strip such as number of LEDs, pin, among others.