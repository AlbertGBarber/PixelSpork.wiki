On this page I'll go over wiring LEDs and some limits and specs for Pixel Spork.

## Wiring LEDs:

To setup a strip of addressable LEDs, you'll generally need three things:

1. **Some addressable LEDs**. These can be any of the types supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-chipsets). For all the examples in the wiki/library, I'll assume that you're using WS21811/12 series of LEDs. 

2. **A micro-controller** that is supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-platforms). Pixel Spork uses Fast LED to write data to your addressable LEDs, so it will only work with Fast LED compatible micro-controllers. Note that for the ESP8266, ESP32, and any other 3.3V based micro-controller, you may need a logic level shifter to control the LEDs. I recommend using a 74HCT245