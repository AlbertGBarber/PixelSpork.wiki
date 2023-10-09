On this page I'll go over wiring LEDs and some limits and specs for Pixel Spork.

## Wiring LEDs:

### What You'll Need:

To setup a strip of addressable LEDs, you'll generally need four things:

1. **Some addressable LEDs**. These can be any of the types supported by [FastLED](https://github.com/FastLED/FastLED/wiki/Overview#supported-chipsets). For all the examples in the wiki/library, I'll assume that you're using WS21811/12 series of LEDs. 

2. **A micro-controller** that is supported by [FastLED](https://github.com/FastLED/FastLED/wiki/Overview#supported-platforms) (except ATtiny's). Pixel Spork uses Fast LED to write data to your addressable LEDs, so it will only work with FastLED compatible micro-controllers. Keep in mind that Pixel Spork is a large, performance intensive library, so while it can run on your classic 8-bit Arduino Uno, I recommend using a more robust 32-bit controller such as an Teensy 3.0+, ESP8266, or ESP32. I personally use a [Wemos D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html), an ESP8266 based micro-controller, for most of my testing. 
 
   Note that for the ESP8266, ESP32, and any other 3.3V based micro-controller, you may need a logic level shifter to control the LEDs. I recommend using a [74ACHT125](https://www.digikey.com/en/products/detail/texas-instruments/SN74AHCT125N/375798), which I have a breakout board for [here](https://github.com/AlbertGBarber/General-PCBs/tree/master/74AHCT125%20Breakout) (or you can just use a breadboard...). You can also try [this](https://hackaday.com/2017/01/20/cheating-at-5v-ws2812-control-to-use-a-3-3v-data-line/) if your LED setup allows it. You can read more about level shifting LEDs [here](https://electricfiredesign.com/2021/03/12/logic-level-shifters-for-driving-led-strips/).

3. **A power supply.** The maximum current needed for a WS2812 LED at full brightness is about 60ma. This may not seem like much, but it adds up fast. A typical 5m strip with 60LEDs/m (300 LEDs total) can in theory draw 18A!!! Granted, that's when running all the LEDs at pure white and max brightness, which is something you're unlikely to do, but you still need to be aware of the potential draw. The point is that when working with addressable LEDs, you'll usually want a dedicated power supply for them. This can be something as basic as a 2-3A 5 or 12V wall-adapter, but you should avoid powering your LEDs directly from your micro-controller, especially if you're new. Keep in mind that FastLED has a built in power limiting [function](https://github.com/FastLED/FastLED/wiki/Power-notes#managing-power-in-fastled), but this should be a fall-back, and not your primary safety feature. 

4. **A computer with the Arduino IDE installed**. Like FastLED, Pixel Spork is programmed using the [Arduino IDE](https://www.arduino.cc/en/software). You can install Pixel Spork as via the IDE's library manager, like you would any other library. Note that due to its complexity, I don't recommend Pixel Spork as your first foray into embedded programming -- it will probably be a bit overwhelming! If you are totally new, you should probably look up some basic tutorials/guides to get a feel for working with embedded systems. Before you try a Pixel Spork program, ensure you can upload to you micro-controller by using the basic Arduino "blink" example.

### Wiring and Connecting LEDs:

Connecting your LEDs to your micro-controller with Pixel Spork is no different than when using any other addressable pixel library. There are already a bunch of great guides for wiring you pixels, so I'll direct you to them instead:

* [The Adafruit Neopixel Uberguide](https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections). A great guide for all things WS2812 (Adafuit's "Neopixels" are just WS2812 equivalent LEDs). Should be required reading for anyone working with addressable LEDs.

* [Sparkfun's WS2812 Guide](https://learn.sparkfun.com/tutorials/ws2812-breakout-hookup-guide/all)

* [FastLED Wiring Guide](https://github.com/FastLED/FastLED/wiki/Wiring-leds)

* [WLED Wiring Guide](https://kno.wled.ge/basics/getting-started/) (for ESP and other 3.3V MC's, just read point 1.)

* [Tempos Lighting Guide](https://www.temposlighting.com/guides/power-any-ws2812b-setup). Has some good pictures of different ways to connect and power strips.

## Pixel Spork Specs and Notes:

Below I'll list various specs, limits, and quick notes for Pixel Spork. Use these as a quick reference. 

### General Stuff:

* Pixel Spork is an Arduino library for controlling addressable LEDS such as the popular WS2812 series.

* Pixel Spork is programmed using the Arduino IDE, you can install Pixel Spork using the IDE's library manager by searching for "Pixel Spork". 

* Pixel Spork is based on the [FastLED](https://github.com/FastLED/FastLED/wiki) library. It uses the library to write to the LEDs. Pixel Spork does not over-write or block any FastLED functions, so you are free to use FastLED alongside Pixel Spork.

* Pixel Spork uses FastLED's [CRGB colors](https://github.com/FastLED/FastLED/wiki/Pixel-reference#crgb-reference).

* For a list of all global variables and class names, see keywords.txt. 

### Compatibility:

* Micro-controllers:

  * Should support all the same micro-controllers as FastLED, [listed here](https://github.com/FastLED/FastLED/wiki/Overview#supported-platforms), this includes most common Arduinos, Teensy's, ESP8266 boards, and ESP32 boards (but with mixed support for some of the newer variants, check Google or the FastLED sub-reddit). The only exception is the ATtiny family of chips, which don't have enough memory to support FastLED and Pixel Spork. 

  * I heavily recommend using a 32-bit micro-controller over a basic 8-bit Arduino. Not only do 32-bit boards generally have a lot more memory, but they are often multiple magnitudes faster. Pixel Spork can be a heavy duty library, especially when using a lot of LEDs and or effects. You'll quickly run into limits with a basic Arduino. I recommend a [Wemos D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html) as a started 32-bit board. 

* Addressable LED Chipsets:

  * Should support all the same chipsets as FastLED, [listed here](https://github.com/FastLED/FastLED/wiki/Overview#supported-chipsets).

### Pixel Spork Classes and More:

#### Segments Sets, Segments, and Sections:

* [Segment Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) wiki page.

* Segment Sets allow you to virtually arrange your LEDs into 1D and 2D shapes. 

* Segment sets are composed of an array of segments, who are, in turn composed of an array of sections. Sections contain the addresses of a group of LEDs.

* Any Segment Set with more than one segment is "2D".

* Segment Sets can have 256 segments. The maximum _total_ number of LEDs you can have in a set is 65,534. 

* Segments can have 256 sections. The maximum total number of LEDs you can have in a single section is 65,534. 

* Sections come in two types, continuous or mixed:

  * Mixed sections have a minimum length of 0, and a maximum of 32,768 LEDs.

  * Continuous sections have a minimum length of -32,768, and a maximum of 32,768 LEDs (negative length are used to represent reversed sets of LEDs).

* The [segDrawUtils](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions) namespace contains various helper functions for drawing with Segment Sets.

* For more segment set notes, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Quick-Segment-Reference-Notes).

#### Effects:

* [Effect Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Basics) wiki page.

* All effects are class-based. 

* All effects require a Segment Set on which to draw. Multiple effects on the same Segment Set are not supported, but simultaneous effects on different Segment Sets are. 

* The maximum update rate for an effect is 65,535ms (ie once every ~65.5sec).

* Effects tagged with **Seg** or **Seg Line** (Seg or SL in the effect's name in code) will automatically be drawn in 2D when given a 2D Segment Set. 

* Each effect has its own dedicated wiki page, see the drop down "Effect List" in the right-hand wiki sidebar.

* To view a short video of each effect, see here.

#### Utility Classes:

* [Utility Class Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics) wiki page.

* Utility classes are used to enhance effects or perform other background tasks.

* They behave almost exactly like effects, but (usually) do not draw.

* Each utility has its own dedicated wiki page, see the right-hand sidebar.

#### Palettes:

* [Palette Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics) wiki page.

* Pixel Spork Palettes are _not_ the same as FastLED palettes. Pixel Spork Palettes consist only of CRGB colors, with no gradient transitions. Graidents can be created from palettes either within specific effects, or by using certain palette utility classes.

* Palettes consist of any array of CRGB colors and a length.

* The maximum number of colors in a palette is 255.

* The [paletteUtilsPS](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Functions) namespace contains various helper functions for interacting with palettes. 

* Pixel Spork has several built-in palettes, listed [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes).

#### Patterns:

* [Pattern Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) wiki page.

* Patterns are usually a sequence of palette indexes. Ie you could have a pattern with the third color in a palette followed by the first, and then by the second. Effects will generally use patterns to sequence colors.

* Patterns consist of an array of indexes (max value 254), and a length.

* The maximum length of a pattern is 65,535. 

* Avoid using 255 as a pattern value because it is used by some effects to mark a background color.

* The [patternUtilsPS](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Functions) namespace contains various helper functions for interacting with patterns. 

* The [generalUtilsPS](https://github.com/AlbertGBarber/PixelSpork/wiki/General-Utils) namespace has various helper functions for generating patterns. 