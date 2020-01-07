The `LEDStrip` class uses the concept of a LED having two colors "assigned" to it - one which is its actual color and the other which is its "prolonged" color. The actual color is what the LED is actually showing. The prolonged color is a color for it to revert or fade back to.

When a prolonged color is set, it signifies that the color isn't just passing by. For example, a Wipe animation would set the prolonged color, while a Pixel Run animation would set the actual color before reverting it back to the prolonged color. This helps prevent overlapping animations from reverting the pixel back to the wrong color due to the second animation accessing the pixel's color while the first animation was still using it. This also allows a fade to fade the pixel from its current actual color back to its current prolonged color, meaning the prolonged color could change in the middle of the fade and the fade would adjust accordingly.

## Usage
Each `setPixelColor()` or `setStripColor()` -type method has an optional argument `prolonged` that defaults to `false`.
If set to `true`, it will set both the actual color* and the prolonged color.

_*Except in cases where the pixel is currently fading, in which case it will skip setting the actual color_