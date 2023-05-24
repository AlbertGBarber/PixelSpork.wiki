## Common Variables and Functions:

While each effect is different, there are some frequently repeated settings and functions, which I will group together here (rather than repeating them on every wiki page). Using common variable names also helps make it easier to understand effects. 

* `rate`: This sets the effect's update interval in ms. Every effect has a rate. Note that the rate is a pointer, so that you can tie it to an external variable. This is explained in more detail in [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* `drawNow` (default true): All effects have this setting. If false, then the effect will be updated as normal, but it will skip writing the color data out the the physical pixels (ie it does not call FastLED show()) (the color data is still written to FastLED's led color buffer array). This is useful when optimizing multiple effects with different update rates by minimizing how often you write out pixel data. Writing out pixel data takes time, particularly when you have a large number of pixels. With multiple effects, you only need to write out the data for your fastest effect, with all others having `drawNow` set false. 

* `colorMode` and `bgColorMode` (default 0): Sets the [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) that will be used with either the drawn or background pixels. The distinction between drawn and background pixels, is generally that drawn pixels have been modified by the effect, while background pixels have not. This probably more easily understood by viewing an effect rather than in words. _A lot_ of effects have these settings. The default of 0 means the effects will just use colors as they normally would (from a palette, chosen at random, etc). 

* `fillBg` (usually default false): Some effects only modify a small number of pixels at a time. This is helpful for keeping the program fast, but in some cases, particularly when using an animated background via a [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes), you want to re-draw all the pixels. Setting this true will fill in all the pixels (usually with a background color and mode) every update cycle. Note that for large amounts of pixels, this may decrease performance.

* `hangTime` (default 0): Mostly used in [Utility Classes](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics). Will pause the effect for the `hangTime` in ms after the effect has finished some action. For example, the [PaletteBlender](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Blender) utility has an optional `hangTime` that starts once it has finished blending from one palette to the next. 

* `setPaletteAsPattern()`: Only featured in effects that use patterns. Sets the effect [pattern](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) to match the current effect [palette](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). For example, for a palette length 5, the pattern would be {0, 1, 2, 3, 4}, which is each color in the palette in order. 

* `numCycles` (or similar): 
