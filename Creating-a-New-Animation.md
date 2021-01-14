There are multiple steps to creating a new animation:

### Required
- Add the animation to the `Animation` enum in [`Animation.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/main/java/animatedledstrip/animationutils/Animation.kt)
  - Annotate with `@NonRepetitive` and/or `@Radial` if appropriate
- Create an `AnimationInfo` instance describing it in [`AnimationInfoPresets.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/main/java/animatedledstrip/animationutils/animationinfo/AnimationInfoPresets.kt)
- Add this `AnimationInfo` instance to the `animationInfoList` at the end of [`AnimationInfoPresets.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/main/java/animatedledstrip/animationutils/animationinfo/AnimationInfoPresets.kt)
- Create the animation itself in [`AnimationDefinitions.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/main/java/animatedledstrip/animationutils/AnimationDefinitions.kt)
  - It should be of type `AnimatedLEDStrip.(AnimationData, CoroutineScope) -> Unit`
  - Annotate with `@NonRepetitive` and/or `@Radial` if appropriate
- Add the animation to the when statement in the run function in [`AnimatedLEDStrip.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/main/java/animatedledstrip/leds/AnimatedLEDStrip.kt)

### Recommended
- Add a test for the animation to [`AnimationTests.kt`](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip/blob/master/src/test/java/AnimationTests.kt)
- Add a wiki page for the animation. See other animations for a template, but it should include:
  - Info about the animation, taken from the `AnimationInfo` instance
  - A description of the animation, likely the same as the documentation comment for the animation
  - An [animation signature](Animation-Signatures) created by the image debugging feature of the library
- Add the name of the animation to the Android app's animation list in [`strings.xml`](https://github.com/AnimatedLEDStrip/AnimatedLEDStripAndroidControl/blob/master/app/src/main/res/values/strings.xml)