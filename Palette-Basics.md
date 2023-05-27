## Palettes  
> Jump to [palette sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics#palette-sets)

Palettes are a struct that stores an array of [FastLED](https://github.com/FastLED/FastLED/wiki/Pixel-reference) colors and the array's length. They are commonly used as the source of colors for effects. 

For example, to define a palette using red, green, and blue for colors you would:
```C
   CRGB rgbPal_arr[] = { CRGB::Red, CRGB::Green, CRGB::Blue }; //create an array of CRGB colors
   palettePS rgbPalette = {rgbPal_arr, SIZE(rgbPal_arr)}; //Create the palette using the CRGB array and the array's length
```

In the above example, the first line defines an array of CRGB colors, storing red, green, blue. The second line creates our palette, named `rgbPalette`, using the CRGB array and the array's length, 3. 

Note that we use the build-in macro, SIZE(), to determine the array's length. This makes our code easier to adjust in the future. For example, if we were using "3", for the palette length input, we would have to change it if we ever added or removed colors from our palette. To make things worst, this would not be caught by the compiler, so if you forgot to change it, you could easily try to read off the end of the array. 

As you can see, defining palettes is pretty easy, just stuff some colors in an array and you're ready to go. Palettes can store up to 255 colors, but I recommend staying between 2-5 colors, which seems to work well with most effects. 

> Note that PixelSpork palettes are not the same as FastLED palettes. I found FastLED palettes to be a bit tricky to define and work with, so I opted to create my own. It should be fairly straight forward to translate a FastLED palette to PixelSpork; for any gradient palette, pick the "main" colors, and use them in the PixelSpork palette. For example, if you had a FastLED palette that was a gradient from orange to purple, you would create a PixelSpork palette using the orange and purple end colors. You can always tweak the palette by adding more mid-gradient colors. In PixelSpork, color gradients are controlled by effects themselves, or are managed by one of the [palette utility classes](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics).

## Manipulating Palettes:

### Palette Functions:

In general you don't change palettes directly, rather you use helper functions or utility classes to manage them. A list of helper functions is available [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Functions). As an example, we will swap the first and last colors in the rgbPalette above:

```C
   //Below we will swap the the first and last colors in rgbPalette 
   CRGB firstColor = paletteUtils::getPaletteColor(rgbPalette, 0); //Get the first color from the palette, and store it in firstColor
   CRGB lastColor = paletteUtils::getPaletteColor(rgbPalette, rgbPalette.length - 1); //Get the last color from the palette, and store it in lastColor
   
   paletteUtils::setColor(rgbPalette, firstColor, rgbPalette.length - 1); //Store the firstColor in at the end of the palette
   paletteUtils::setColor(rgbPalette, lastColor, 0); //Store the lastColor in at the start of the palette
```

The first two lines use the palette helper function namespace, paletteUtils, to store the colors at the start and end of the palette in `firstColor` and `lastColor` by using the `getPaletteColor()` helper function. This function takes a palette and an index (uint8_t) as an argument. The index is the position in the palette's array that we want the color from. In this case 0 (the first index) and `rgbPalette.length - 1` (2) (the last index).

The next two lines, use the `setColor()` helper function to set the colors at the first and last index of rgbPalette. It works much the same way as `getPaletteColor()`, taking the palette, the color we want to set, and the index that we want to set it at and arguments. 

A full list of helper functions is available [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Functions), however a lot of common palette tasks can be automated using palette utility functions, as explained below.

### Palette Utilities:

## Using Palettes:

If an effect uses a palette, it will probably be required in its constructor. In most effects, the effect's palette is a pointer, which is tied to the palette you provide in the constructor. This is covered in more detail [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers). As part of the magic of pointers, if to change a color in the effect

## Advanced Stuff:

## Palette Sets