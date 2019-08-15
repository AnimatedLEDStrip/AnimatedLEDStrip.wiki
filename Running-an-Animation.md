Animations are run by sending an AnimationData instance to the run method of an AnimatedLEDStrip:
```
val leds = AnimatedLEDStrip(240, 10)
val animation = AnimationData()
                  .animation(Animation.WIPE)
                  .direction(Direction.FORWARD)
                  .color(CCGreen)
leds.run(animation)
```

## [AnimationData](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-animation-data/index.html)
### Animation Parameters
The `AnimationData` class holds information about the animation that will be run including parameters such as
color, direction, etc. See individual animation pages for details on which parameters are required, optional, or not used for that animation.
#### Animation: `Animation` (required)
The animation that will be run. See the [`Animation`](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.animationutils/-animation/index.html) enum for options.

#### Color: `MutableList<ColorContainerInterface>`
A list of the `ColorContainer`s used in the animation.

There are a couple of methods for manipulating the list without directly accessing it:
- `color()` takes two arguments. The first is a `ColorContainer` (or `PreparedColorContainer`), a `Long` or `Int`, or a hexadecimal `String`. The second is an `Int` representing where in the list it should be added (defaults to 0)
- `addColor()` takes only the first argument and appends it to the end of the list
- `color0()`, `color1()`, `color2()`, `color3()` and `color4()` are shortcuts for getting and setting the first 5 colors

#### Continuous: `Boolean`
Specifies if an animation will run endlessly until stopped (default = `true`).

#### Delay
The delay to be used in the animation. Usage is animation-dependent but is usually used as the delay between iterations of a loop in the animation.

There are three levels of control for delays:
- For basic control, you can use the `speed: AnimationSpeed` parameter. Speed can be set to `SLOW`, `DEFAULT` or `FAST`, which are 1/2, 1 or 2 times the normal speed, respectively, using the `AnimationSpeed` enum.
- For a little more control, use the `delayMod: Double` parameter. This allows you to set a multiplier for the default speed of the animation.
- For fine control, use the `delay: Long` parameter. The exact delay in milliseconds can be set.

#### Direction: `Direction`
The 'direction' the animation should run. Options are `Direction.FORWARD` (moving away from the signal source) and `Direction.BACKWARD` (moving towards the signal source).

#### Spacing: `Int`
The spacing used in the animation. Typically the spacing between lit LEDs, such as with the [Multi-Pixel Run](Multi-Pixel-Run)-type animations.

### Creating an AnimationData instance
An AnimationData instance is created with `AnimationData()`. After creation, you can modify the values stored in the instance before running its animation. This can be done in one of two ways:
#### Method Chaining
Every parameter has methods that will set its value and return the AnimationData instance. Thus, method calls can be chained together:
```
val animation1 = AnimationData().animation(Animation.COLOR).color(0xFF)
val animation2 = AnimationData()
                   .animation(Animation.MULTIPIXELRUN)
                   .color1(CCBlue)
                   .direction(Direction.FORWARD)
                   .spacing(5)
```
#### Property Access
All parameters are public, thus they can be set as properties:
```
val animation3 = AnimationData().apply {
    animation = Animation.SPARKLE
    color1 = "0xFFFF"
}
animation3.delay = 50
```
**Note: It is recommended to set the animation parameter first, as it is required and used to find default values for delay and spacing when applicable.**