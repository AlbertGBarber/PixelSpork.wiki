On this page I'll go over wiring LEDs and some limits and specs for Pixel Spork.

## Wiring LEDs:

### What You'll Need:

To setup a strip of addressable LEDs, you'll generally need three things:

1. **Some addressable LEDs**. These can be any of the types supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-chipsets). For all the examples in the wiki/library, I'll assume that you're using WS21811/12 series of LEDs. 

2. **A micro-controller** that is supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-platforms) (except ATiny's). Pixel Spork uses Fast LED to write data to your addressable LEDs, so it will only work with Fast LED compatible micro-controllers. Keep in mind that Pixel Spork is a large, performance intensive library, so while it can run on your classic 8-bit Arduino Uno, I recommend using a more robust 32-bit controller such as an Teensy 3.0+, ESP8266, or ESP32. I personally use a [Wemos D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html), an ESP8266 based micro-controller, for most of my testing. 
 
   Note that for the ESP8266, ESP32, and any other 3.3V based micro-controller, you may need a logic level shifter to control the LEDs. I recommend using a [74ACHT125](https://www.digikey.com/en/products/detail/texas-instruments/SN74AHCT125N/375798), which I have a breakout board for [here](https://github.com/AlbertGBarber/General-PCBs/tree/master/74AHCT125%20Breakout) (or you can just use a breadboard...). You can also try [this](https://hackaday.com/2017/01/20/cheating-at-5v-ws2812-control-to-use-a-3-3v-data-line/) if your LED setup allows it. You can read more about level shifting LEDs [here](https://electricfiredesign.com/2021/03/12/logic-level-shifters-for-driving-led-strips/).

3. **A power supply.** The maximum current needed for a WS2812 LED at full brightness is about 60ma. This may not seem like much, but it adds up fast. A typical 5m strip with 60LEDs/m (300 LEDs total) can in theory draw 18A!!! Granted, that's when running all the LEDs at pure white and max brightness, which is something you're unlikely to do, but you still need to be aware of the potential draw. The point is that when working with addressable LEDs, you'll usually want a dedicated power supply for them. This can be something as basic as a 2-3A 5 or 12V wall-adapter, but you should avoid powering your LEDs directly from your micro-controller, especially if you're new. Keep in mind that Fast LED has a built in power limiting [function](https://github.com/FastLED/FastLED/wiki/Power-notes#managing-power-in-fastled), but this should be a fall-back, and not your primary safety feature. 

### Wiring and Connecting LEDs:





