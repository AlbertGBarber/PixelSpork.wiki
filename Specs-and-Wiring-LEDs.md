On this page I'll go over wiring LEDs and some limits and specs for Pixel Spork.

## Wiring LEDs:

To setup a strip of addressable LEDs, you'll generally need three things:

1. **Some addressable LEDs**. These can be any of the types supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-chipsets). For all the examples in the wiki/library, I'll assume that you're using WS21811/12 series of LEDs. 

2. **A micro-controller** that is supported by [Fast LED](https://github.com/FastLED/FastLED/wiki/Overview#supported-platforms). Pixel Spork uses Fast LED to write data to your addressable LEDs, so it will only work with Fast LED compatible micro-controllers. Note that for the ESP8266, ESP32, and any other 3.3V based micro-controller, you may need a logic level shifter to control the LEDs. I recommend using a [74ACHT125](https://www.digikey.com/en/products/detail/texas-instruments/SN74AHCT125N/375798), which I have a breakout board for [here](https://github.com/AlbertGBarber/General-PCBs/tree/master/74AHCT125%20Breakout) (or you can just use a breadboard...). You can also try [this](https://hackaday.com/2017/01/20/cheating-at-5v-ws2812-control-to-use-a-3-3v-data-line/) if your LED setup allows it. You can read more about level shifting LEDs [here](https://electricfiredesign.com/2021/03/12/logic-level-shifters-for-driving-led-strips/).

3. **A power supply.**