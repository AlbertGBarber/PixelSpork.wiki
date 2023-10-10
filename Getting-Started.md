### Welcome to Pixel Spork!

Pixel Spork is an Arduino library for controlling addressable LEDs, such as the popular WS2812/WS2811/Neopixel chips. On this page I'll go over the core aspects of Pixel Spork and what you'll need to get yourself going. This page also serves as the starting point to the Starting Guide, which you can follow using the right-hand wiki navigation sidebar. The guide is intended to help introduce you to Pixel Spork's features, and includes runnable code examples with explanations. It should give you what you need to start writing your own code, or point you in the right direction at least. 

If you're new to Pixel Spork, I recommend going through the whole Starting Guide before jumping off into individual topics or trying to write your own code.

### Prerequisites and Expectations:

### Pixel Spork's Core Features:

Pixel Spork is a _big_ library, featuring over 40 deeply customizable effects, numerous utilities, a segment system for virtually arranging your LEDs, and much more. It is overwhelming for me at times, so I expect the same will be true for you. Thankfully most of Pixel Spork's features are compartmentalized, so you only need to interact with them if you want to use them. This lets you can build up your code and knowledge at your own pace. I try to provide numerous examples and code snippets, so hopefully, even if you don't completely understand something, you'll be able to copy-and-paste your way to victory!

#### Segment Sets, Segments, and Sections:

Segment Sets allow you to virtually re-arrange your LEDs into 1 or 2D shapes in code. For example, lets say I had several equal rows of LEDs arranged into a matrix. Because addressable LEDs can only be connected to form a line, without any external intervention, my matrix is really just zig-zagging line. I need to use a Segment Set to form it into a fully 2D matrix. 

Segment Sets are _the_ core of Pixel Spork; they are very much the reason for this library's existence. Every effect requires a Segment Set to draw on, so any Pixel Spork code will have at least one Segment Set. Needless to say, **understanding the basics of Segment Sets is critical to using Pixel Spork. Combined with effects, they are probably the only two parts of this library that you really should understand.**

To read about Segment Sets, see the wiki pages under "Segments" in the right-hand sidebar. For code examples that examine Segment Sets, see [Basic Setup](https://github.com/AlbertGBarber/PixelSpork/wiki/Basic-Setup) and [2D Segment Sets for 2D Effects](https://github.com/AlbertGBarber/PixelSpork/wiki/2D-Segment-Sets-for-2D-Effects).

#### Effects:



#### Utility Classes

#### Palettes and Patterns:

#### Color Modes:


### Outro:

