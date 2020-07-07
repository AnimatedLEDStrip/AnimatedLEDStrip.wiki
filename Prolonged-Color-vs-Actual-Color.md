The `LEDStrip` class uses the concept of a LED having two colors "assigned" to it - one which is its "temporary" color and the other which is its "prolonged" color. The temporary color is what the LED is actually showing. The prolonged color is a color for it to revert or fade back to.

When a prolonged color is set, it signifies that the color isn't just passing by. For example, a Wipe animation would set the prolonged color, while a Pixel Run animation would set the temporary color before reverting it back to the prolonged color. This helps prevent overlapping animations from reverting the pixel back to the wrong color due to the second animation accessing the pixel's color while the first animation was still using it. This also allows a fade to fade the pixel from its current temporary color back to its current prolonged color, meaning the prolonged color could change in the middle of the fade and the fade would adjust accordingly.

## Usage
When setting the color of a pixel or the whole strip, there are two versions of each method, one for the temporary and one for the prolonged color.
For example: `setTemporaryPixelColor()` and `setProlongedPixelColor()`.

__Note:__ Setting the prolonged color will set the temporary color _unless if the pixel is currently fading_
