## Overview:

In this example, we'll go over Pixel Spork palettes and utility classes. Note that this example builds on the previous examples in the "Starter Guide" at the top of the right-hand wiki sidebar, so I won't be going over anything that's already been covered in a previous example.

In the example, we'll create two palettes, a Palette Blender utility, and a Twinkle effect. Palette Blenders blend from one palette to another over time, with additional options to loop the blend and randomize the palette. We'll combine the Palette Blender with our two palettes to create a blend palette with ever changing colors. The Twinkle effect fades random LEDs in and out using palette colors. We'll combine our blended palette with the effect to create a set of color shifting and fading LEDs. 

We'll re-use the same Segment Set as in the "Basic Setup" example, replicating the strip in 1D line as it is physically connected.

## Palettes:

In Pixel Spork, a Palette is a set of FastLED [CRGB](https://github.com/FastLED/FastLED/wiki/Pixel-reference#crgb-reference) colors. Typically, an effect will use a Palette as the source of its colors. For example, if we had a Palette containing red, green, and blue, any effects using the Palette would use red, green, and blue for their colors. 

Defining a Palette is simple, all you need to do is create an array of CRGB colors. In this example, we create two palettes with three random colors each:

The first palette:
```C
//Create an array of random CRGB colors
CRGB palette0_arr[] = { colorUtilsPS::randColor(), colorUtilsPS::randColor(), colorUtilsPS::randColor() };

//Create the palette, "palette0" using the color array, and the array's length
palettePS palette0 = { palette0_arr, SIZE(palette0_arr) };
```
In the first line in the code above, we create an array (`palette0_arr`) of three randomly generated CRGB colors, using the `[colorUtilsPS](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Utils)` namespace `randColor()` function for each color. In this example, we're using random colors, but if we wanted specific colors, we could add them like: `{ CRGB::Red, CRGB::Green, CRGB::Blue }`.

In the second line, we create the Palette itself, named `palette0`, using the color array above and the array's length (automatically set using [SIZE()](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions)). We can now pass palette0 to any effect that uses a Palette to color the effect. Note that usually effects will use all the colors in a Palette, so it's important to limit how long the Palette is. I find that for most effects, between 2 and 5 colors works best. Note that while you _can_ change a Palette's colors and length during runtime, it's usually easier to just define multiple palettes and swap between them.

You can read more about Palettes [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics).

Pixel Spork has a set of predefined Palettes listed [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes).

Finally, the second palette is defined in much the same way as the first:
```C
//Create a second palette, "palette1"
CRGB palette1_arr[] = { colorUtilsPS::randColor(), colorUtilsPS::randColor(), colorUtilsPS::randColor() };
palettePS palette1 = { palette1_arr, SIZE(palette1_arr) };
```

## Utility Classes and Palette Blender:

Utility classes are helpers for your effects. The behave almost exactly like effects, but instead of drawing (usually), they produce or change something over time such as a Palette or other variable. Think of them as an enhancer for your effects. In this example, we'll use the [Palette Blender](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Blender) utility class, but there are lots of other utility classes. You can read more about them [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics).






