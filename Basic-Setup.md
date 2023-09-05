## Overview:

Note that this page is intended to be paired with the library's "Basic_Setup" code example, and provides a more detailed explanation of the example.

This example displays the bare minimum amount of code needed to use Pixel Spork. It assumes that you already have an LED strip and micro-controller setup, connected, and ready to go. For help with connecting LEDs, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Specs-and-Wiring-LEDs).

For the code we need:
1. The basic FastLED setup needed for controlling the LEDs.
2. A Segment Set.
3. An effect to draw. 

## 1. A basic FastLED setup:

Pixel Spork uses the FastLED library to handle writing color data to the LEDs and various other behind-the-scenes interfacing tasks. So, to use Pixel Spork, we have to configure our LEDs using FastLED. Note that while an understanding of FastLED is useful, it is not required to use Pixel Spork; the basic FastLED setup shown below should be sufficient for almost all Pixel Spork programs.

We do this using the code below:
```C
//How many LEDs in your strip?
#define NUM_LEDS 60

//Define the data pin for your LEDs
#define DATA_PIN 4

//Define the array of leds
CRGB leds[NUM_LEDS];

//--------Some other, unrelated code-----------------

//FastLED setup in the Arduino Setup function
void setup() {

    //Setup your LED strip using FastLED
    //This setup assumes you're using WS2812 LEDs
    //For other LED type setups, see the FastLED Blink example
    FastLED.addLeds<NEOPIXEL, DATA_PIN>(leds, NUM_LEDS);  // GRB ordering is assumed

    //Set a strip brightness
    FastLED.setBrightness(40);
}
```
The first few lines are fairly simple, defining how many LEDs there are in your strip (`NUM_LEDs`), and what micro-controller pin they are connected to (`DATA_PIN`) (Note that some types of LEDs may require a second data pin, see FastLED's example for more). Adjust the pin and LED count to match your strip.

However, the line `CRGB leds[NUM_LEDS]` needs some explanation. When the code writes colors out to your strip, it needs to re-send color data to all the LEDs, even if you only changed the color for a single one. In order to write the data out, FastLED needs to store the color data somewhere. That somewhere is a big array of [CRGB](https://github.com/FastLED/FastLED/wiki/Pixel-reference#crgb-reference) color objects, with one entry for each LED's color. You can name the array anything you like, but its length should be the same as the number of LEDs in your strip.

> Note that while FastLED supports using multiple-dimensional color arrays, Pixel Spork does not. If you want to have parallel outputs using multiple pins, follow the setup [here](https://github.com/FastLED/FastLED/wiki/Parallel-Output). 

Next, we move to the Arduino Setup() function where we add our LEDs to FastLED using `FastLED.addLeds<NEOPIXEL, DATA_PIN>(leds, NUM_LEDS)`. This line tells FastLED (and Pixel Spork) that there is a strip of Neopixel (WS2812) LEDs of length 60 (`NUM_LEDS`) attached to pin 4 (`DATA_PIN`) of your micro-controller. If you're using a different type of LED, you'll need to adjust this line to match, you can read more about that [here](https://github.com/FastLED/FastLED/wiki/Basic-usage#setting-up-the-leds). 

Finally, we set the strip's brightness using `FastLED.setBrightness(40)` (max 255).

That's all for the FastLED setup!

## 2. A Segment Set:




