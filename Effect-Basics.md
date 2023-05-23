## Creating Effects:

In PixelSpork, every effect is contained in it's own class. To create an instance of an effect, you call its constructor.

For example, to create an instance of the `RainbowCyclePS` effect you would write:

      RainbowCyclePS rainbowCycle(mainSegments, 30, true, 80); 

The first part of this statement, `RainbowCyclePS`, is the effect name, while the second, `rainbowCycle`, is the name of the instance of the effect. The instance name can be anything you like. The arguments in brackets, `(mainSegments, 30, true, 80)`, specify the options for the effect, including what `segmentSet` it will be drawn on (more on that below), how quickly the effect updates, and may others. The number and types of arguments correspond to one of the effect's constructors (effects can have multiple constructors with different sets of options for different situations).

You can have as many instances of an effect as you like (as long as you have enough memory). They would all be unique from one another, having their own settings, and being updated and drawn independently.

In the example above, we were using this constructor from `RainbowCyclePS`:

     RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direct, uint16_t Rate);

You can match up the arguments with those in the example above, so our `rainbowCycle` will be drawn on `mainSegments`, the rainbows will be length 30, move in the "true" (positive) direction, with an update rate of 80ms.

Each effect has it's own dedicated wiki page that explains in detail what the effect does, its constructors, settings, etc. It also includes pre-filled constructor examples to get you started. 

Note that there is an alternative way to create effects involving pointers, which is handy when managing multiple or temporary effects. This method is best explained in the [Effects Advanced](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced).

## Updating and Drawing Effects:

All effects have an `update()` function, that updates and draws the effect. 

Using the above example, to update our `rainbowCycle`, we would call:

     rainbowCycle.update();

Note that the effect updates at the it's update rate (80ms in our example). This means that whenever we call `update()` the effect checks if 80ms have passed since the previous update. If so, then the effect updates and re-draws itself, if not, then the update is skipped.

There are some additional tricks when working with multiple effects, read about them on the [Effects Advanced](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced) page.

## Changing Effect Settings:

Changing effect variables is similar to calling the `update()` above. 
Using `rainbowCycle` as an example again. To change the effect's direction, we would do:

     rainbowCycle.direct = false;

Note that not all effect variables can be changed directly, some may require a function call, such as changing the `length` of our `rainbowCycle`:

     rainbowCycle.setLength(50);

This changes the length of the rainbows to 50. Functions are usually needed when multiple variables need to be changed at once, often behind the scenes, as is the case with `length`. These functions and settings are specified on the effect's wiki page. 

Finally, some settings are stored as pointers. This is a more advanced subject, which is best explained on the [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) page.

## Common Variables and Functions:

While each effect is different, there are some frequently repeated settings and functions, which I will group together here (rather than repeating the on every wiki page).

* `rate`: This sets the effect's update interval in ms. Every effect has a rate. Note that the rate is a pointer, so that you can tie it to an external variable. This is explained in more detail in [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).
* `drawNow` (default true): All effects have this setting. If false, then the effect will be updated as normal, but it will skip writing the color data out the the physical pixels (ie it does not call FastLED show()) (the color data is still written to FastLED's led color buffer array). This is useful when optimizing multiple effects with different update rates by minimizing how often you write out pixel data. Writing out pixel data takes time, particularly when you have a large number of pixels. With multiple effects, you only need to write out the data for your fastest effect, with all others having `drawNow` set false. 
* `fillBg` (usually default false):

Add notes about common effect vars, rate, drawNow, fillBG, colorModes, randMode, setPaletteAsPattern(), numCycles