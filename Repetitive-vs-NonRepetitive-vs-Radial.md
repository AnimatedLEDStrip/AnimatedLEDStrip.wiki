## Non-Repetitive (![Non-Repetitive](https://img.shields.io/badge/%20-non%20repetitive-lightgrey.svg))
Some animations are tagged with a [`@NonRepetitive`](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-non-repetitive/index.html) annotation. This denotes that it doesn't make sense to run the animation multiple times in a row with the same parameters without another animation modifying the strip. Examples of this are:
- [Splat](Splat)
- [Stack](Stack)
- [Wipe](Wipe)
- "__ to Color"-type animations:
  - [Bounce to Color](Bounce-to-Color)
  - [Multi-Pixel Run to Color](Multi-Pixel-Run-to-Color)
  - [Sparkle to Color](Sparkle-to-Color)

## Repetitive (![Repetitive](https://img.shields.io/badge/%20-repetitive-blue.svg))
All other animations are 'Repetitive' animations that usually look better when run endlessly.

## Radial (![Radial](https://img.shields.io/badge/%20-radial-yellow.svg))
A Radial animation (annotated with [`@Radial`](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-radial/index.html)) is one which starts at a central point and radiates outward. Radial animations can be non-repetitive or repetitive. Examples include [Ripple](Ripple) and [Splat](Splat).