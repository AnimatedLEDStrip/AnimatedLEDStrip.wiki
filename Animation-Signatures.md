## Reading an Animation Signature

An animation signature is a visual representation of an animation where the whole animation can be seen at once.
Each row of pixels is a single render of the LED strip and each column is one pixel.
This is an example using the [Sparkle to Color](Sparkle-to-Color) animation signature:

![Animation Signature Key](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/Animation%20Signature%20Key.png)

Longer animations may require multiple columns to show the whole signature in a reasonably sized image.
Each set of columns is separated by a few columns of dark gray pixels.
An example of this is the [Stack](Stack) animation's signature:

![Stack Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/animation-signatures/stack.png)

## Usage

Animation signatures are useful for debugging new animations.
They can be enabled by setting `isRenderLoggingEnabled` to `true` in the `StripInfo` instance for the strip.

## Multi-Dimensionality

With the transition to supporting more than one dimension for the strip, this now makes animation signatures harder for some animations.
At this time, we'll continue using animation signatures in the same way.
