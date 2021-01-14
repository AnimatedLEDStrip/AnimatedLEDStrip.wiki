Animations are run by sending an `AnimationToRunParams` instance to the `startAnimation` method of an `AnimationManager`:

```kt
val animation = AnimationToRunParams()
                    .animation("Fireworks")
                    .addColor(ColorContainer.Green)
                    .intParam("interMovementDelay", 50)

ledStrip.animationManager.startAnimation(animation)
```

## [AnimationToRunParams](https://animatedledstrip.github.io/AnimatedLEDStrip/animatedledstrip-core/animatedledstrip.leds.animationmanagement/-animation-to-run-params/index.html)

The `AnimationToRunParams` class holds information about the animation that will be run including parameters such as the animation's name, the number of times to run the animation, the colors to use, etc.

### Common Parameters

There are 6 parameters that are common to all animations:
- `animation` - The name of the animation to run. Capitalization, spaces, underscores, hyphens, and parenthesis are removed before trying to identify the animation
- `colors` - A list of [`ColorContainer`s](Using-ColorContainers) for the animation. [See below](#setting-animation-colors) for an explanation about all the ways to set these colors
- `id` - A string identifying the specific running animation instance. This is set to a random number between 0 and 99999999 if not set
- `section` - The section of the strip to run the animation on. Leaving this unset or setting it to an empty string will run the animation on the full strip
- `runCount` - The number of times to run the animation. A negative number will make the animation run until it is manually stopped. `0` will use the default value for that animation
- `direction` - Some animations have a specific direction they will appear to travel in. This parameter may be replaced by a `directionParams` map at a later date

To set a common parameter, either set it in the constructor or use an extension method to set it.

```kt
AnimationToRunParams(animation = "Fireworks",
                     runCount = 5)

// is equivalent to

AnimationToRunParams()
    .animation("Fireworks")
    .runCount(5)
```

### Animation-Specific Parameters

Each animation can request as many parameters as it wants, as long as those parameters are of type `Int`, `Double`, `String`, `Location`, `Distance`, `Rotation`, or `Equation`.
See [Creating a New Animation](Creating-a-New-Animation) for more details about how animations specify their parameters.
Each parameter is identified by a string.
Each data type has its own map in an `AnimationToRunParams`, mapping strings to the specified type.
For example, any integer parameters are set using the `intParams` map.

Note that any parameters that the animation didn't explicitly request will be dropped before the animation is run. To know which parameters the specific animation wants, look at the animation's page in this wiki, or look at the `AnimationInfo` instance that defines information about that animation.

To set a parameter, the easiest way is with the `<type>Param()` extension method for that type of data.

```kt
AnimationToRunParams()
    .intParam("paramName", 5)
```

### Setting Animation Colors

There are a few extension methods for adding colors easily:
- `color(color: Any, index: Int = 0)` takes two arguments. The first is a `ColorContainer` (or `PreparedColorContainer`), a `Long` or `Int`, or a hexadecimal `String`. The second is an `Int` representing where in the list of colors it should be added (defaults to 0). If the list of colors does not include the index requested, ColorContainers (ColorContainer.Black) will be added to fill the gap required to put that color at the requested index
- `addColor()` and `addColors()` takes only the color argument and appends it to the end of the list
- `color0()`, `color1()`, `color2()`, `color3()` and `color4()` are shortcuts for setting the first 5 colors

### Creating an `AnimationToRunParams` instance

An `AnimationToRunParams` instance is created with `AnimationToRunParams()`.
After creation, you can modify the values stored in the instance before preparing the parameters for starting to run the animation.
This can be done in one of two ways:

#### Method Chaining

Every parameter has methods that will set its value and return the AnimationToRunParams instance.
Thus, method calls can be chained together:

```kt
val animation1 = AnimationToRunParams().animation("Color").addColor(0xFF)
val animation2 = AnimationToRunParams()
                     .animation("Ripple")
                     .color1(ColorContainer.Blue)
                     .runCount(10)
                     .doubleParam("movementPerIteration", 5.0)
```

#### Property Access

All parameters are public, thus they can be set after construction:

```kt
val animation3 = AnimationToRunParams().apply {
    animation = "Sparkle"
    section = "sec1"
}
animation3.runCount = 50
```