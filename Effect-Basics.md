## Creating Effects:

In PixelSpork, every effect is contained in it's own class. To create an instance of an effect, you call it's constructor.

For example, to create an instance of the `RainbowCyclePS` effect you would write:

      RainbowCyclePS rainbowCycle(mainSegments, 30, true, 80); 

The first part of this statement, `RainbowCyclePS`, is the effect name, while the second, `rainbowCycle`, is the name of the instance of the effect. The instance name can be anything you like. The arguments in brackets, `(mainSegments, 30, true, 80)`, specify the options for the effect, including what `segmentSet` it will be drawn on (more on that below), how quickly the effect updates, and many others. The number and types of arguments correspond to one of the effect's constructors (effects can have multiple constructors with different sets of options for different situations).

You can have as many instances of an effect as you like (as long as you have enough memory). They would all be unique from one another, having their own settings, and being updated and drawn independently. For example, you could have two `RainbowCyclePS` effects, called `rainbow1` and `rainbow2`, that draw on different segment sets. Both effects operate independently, having no attachment to one another.

In the example above, we were using this constructor from `RainbowCyclePS`:

     RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direct, uint16_t Rate);

You can match up the arguments with those in the example above, so our `rainbowCycle` will be drawn on `mainSegments`, the rainbows will be `length` 30, move in the "true" (positive) direction (`direct`), with an update `rate` of 80ms.

Each effect has it's own dedicated wiki page that explains in detail what the effect does, its constructors, settings, etc. It also includes pre-filled constructor examples to help get you started. 

Note that there is an alternative way to create effects involving pointers, which is handy when managing multiple or temporary effects. This method is best explained in the [Effects Advanced](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced).

## Updating and Drawing Effects:

All effects have an `update()` function, that updates and draws the effect. 

Using the above example, to update our `rainbowCycle`, we would call:

     rainbowCycle.update();

Note that the effect updates at it's update rate (80ms in our example). This means that whenever we call `update()` the effect checks if 80ms have passed since the previous update. If so, then the effect updates and re-draws itself, if not, then the update is skipped.

There are some additional tricks when working with multiple effects, read about them on the [Effects Advanced](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced) page.

## Changing Effect Settings:

Changing effect variables is similar to calling the `update()` above. 
Using `rainbowCycle` as an example again. To change the effect's direction, we would do:

     rainbowCycle.direct = false;

Note that not all effect settings can be changed directly, some may require a function call, such as changing the `length` of our `rainbowCycle`:

     rainbowCycle.setLength(50);

This changes the length of the rainbows to 50. Functions are usually needed when multiple variables need to be changed at once, often behind the scenes. These functions and settings are specified on the effect's wiki page. 

Finally, some settings are stored as pointers. This is a more advanced subject, which is best explained on the [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) page.

## Segment Sets:

Every effect is drawn on a specific [Segment Set](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics), which is always supplied as an argument in the effect constructors (usually as the first argument). The segment set provides the led configuration that tells the effect where to draw. Think of the segment set as a blank canvas, and the effect, the paint. You need both paint and a canvas to make a painting, and both contribute to how the end painting looks. 

For most effects, it's safe to change the segment set after the effect has been created, although in a few cases it may require calling one of the effect's functions (this is specified in the effect's wiki documentation). 

## Common Variables:

While each effect's wiki page specifies all it's settings, there are some variables that are common to most effects. Rather than explain them on every wiki page, i have grouped them together [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions).
