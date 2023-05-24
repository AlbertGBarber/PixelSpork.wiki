## Common Variables and Functions:

While each effect is different, there are some frequently repeated settings and functions, which I will group together here (rather than repeating the on every wiki page).

* `rate`: This sets the effect's update interval in ms. Every effect has a rate. Note that the rate is a pointer, so that you can tie it to an external variable. This is explained in more detail in [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* `drawNow` (default true): All effects have this setting. If false, then the effect will be updated as normal, but it will skip writing the color data out the the physical pixels (ie it does not call FastLED show()) (the color data is still written to FastLED's led color buffer array). This is useful when optimizing multiple effects with different update rates by minimizing how often you write out pixel data. Writing out pixel data takes time, particularly when you have a large number of pixels. With multiple effects, you only need to write out the data for your fastest effect, with all others having `drawNow` set false. 

* `fillBg` (usually default false):

Add notes about common effect vars, rate, drawNow, fillBG, colorModes, randMode, setPaletteAsPattern(), numCycles