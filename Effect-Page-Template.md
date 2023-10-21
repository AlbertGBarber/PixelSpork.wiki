See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

(see [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes))

## Description:

Warning, this effect uses dynamic memory allocation related to <<X>>. If you plan changing <<X>> during runtime you should set its length to the maximum expected value when you create the effect. This helps prevent memory fragmentation while ensuring that you have enough memory to run the effect. You can read more about memory management [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation). Also note that if you create this effect without a pattern (ie using your palette as the pattern), a pattern will be created dynamically. This is also true if you call `setPaletteAsPattern()` later.

## Inputs Guide & Notes:

## Example Calls: 
```Rust

```

## Constructor Definitions:
```C++

```
## Constructor Inputs:

* palettePS **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* patternPS **[pattern]()** (optional, see constructors) -- The color pattern the effect will use. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* CRGB **[bgColor]()** -- The color used for background pixels. See `bgColorOrig` below for more info. 

* uint16_t **[rate]()** -- Update rate (ms). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

### Class Functions:

* blah
  ```C++
  uint16_t someFunction( uint16_t someArg ); 
  ```
* Sets the effect pattern to match the current effect palette. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) for more. 
  ```C++
  void setPaletteAsPattern();
  ```
* Updates the effect. 
  ```C++
  void update();
  ```

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels.

* CRGB **[bgColorOrig]()** -- The default target of the effect's `bgColor` pointer variable. Will be set to the passed in `bgColor` from the constructor. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details.

* type **[var]()** (default 255) -- desc

## Reference Vars:

* type **[var]()** -- desc

## Flags:

* type **[var]()** -- desc