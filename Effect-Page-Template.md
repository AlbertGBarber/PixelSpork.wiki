See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

(see [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes))

The color pattern the effect will use. See [Patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics).

## Description:

## Inputs Guide & Notes:

## Example Calls: 
``` C

```

## Constructor Definitions:
``` C

```
## Constructor Inputs:

* `rate` -- Update rate (ms). See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more.

### Class Functions:

* `setPaletteAsPattern()`: Sets the effect pattern to match the current effect palette. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. 
* `update()` -- Updates the effect. 

## Other Settings:

* `colorMode` (default 0) -- sets the color mode for the waves (see [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes))
* `bgColorMode` (default 0) -- sets the color mode for the spacing pixels (see [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes))
* `bgColorOrig` -- The default target of the effect's bgColor pointer variable. Will be set to the passed in bgColor from the constructor. See [Pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details.
* `var` (default 255) -- desc

## Reference Vars:

* `var` -- desc

## Flags:

* `var` -- desc