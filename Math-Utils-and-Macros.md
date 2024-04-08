> Jump to:
  * [Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Math-Utils-and-Macros/#functions).
  * [Macros](https://github.com/AlbertGBarber/PixelSpork/wiki/Math-Utils-and-Macros/#macros).

## Intro:
This page lists various helper math functions and general macros. Unlike other utility function sets, these functions are _not_ part of a namespace, so you can just call them directly. Keep in mind that FastLED already provides a large number of math functions, with the functions on this page filling in any gaps. 

_You can also find these functions in "mathUtilsPS.h" and "mathUtilsPS.cpp"._

## Functions:

* ```C++
  uint16_t mod16PS(uint16_t num1, uint16_t num2);
  ```
  A fast mod for _unsigned_ 16 bit numbers. Mods `num1` by `num2`, ie `num1 % num2`. The function is based on the FastLED "mod8" function.

* ```C++
  uint16_t addMod16PS(uint16_t num1, uint16_t num2, uint16_t modNum);
  ```
  A fast "addition and mod" for _unsigned_ 16 bit numbers, a very common occurrence in the Pixel Spork. Adds `num1` to `num2` and mods the result by `modNum`, ie `(num1 + num2) % modNum`. This is very useful for incrementing values while constraining them to a maximum value. The function is based on the FastLED "addmod8" function. Note that the sum of `num1` and `num2` shouldn't be greater than the uint16_t maximum, 65535. This is unlikely at the sorts of scales Pixel Spork is expected to operate on, so I don't usually check for it in my code, but it should be noted nonetheless. 

* ```C++
  uint8_t clamp8PS(int16_t in, uint8_t min, uint8_t max);
  ```
  Clamps an _unsigned_ 8 bit input to be between the supplied `min` and `max`. In other words, if the input falls outside of the range of _min_ to _max_, it will either be set to _min_ or _max_ according to which side of the range it falls on. If the input is within the range, it is returned unchanged. Note that the input is an `int16_t` to allow for negative numbers, but the clamp range is for unsigned 8 bit numbers, ie 0 - 255. 

* ```C++
  uint16_t clamp16PS(int32_t in, uint16_t min, uint16_t max);
  ```
  Same as `clamp8` above, but for _unsigned_ 16 bit inputs. Note that the input is an `int32_t` to allow for negative numbers, but the clamp range is for unsigned 16 bit numbers, ie 0 - 65535. 

* ```C++
  uint16_t qSubD_PS(uint16_t x, uint16_t y);
  ```
  Digital unsigned subtraction, subtracting `y` from `x`. If `y > x`, the result is `y`, otherwise the result is 0. For unsigned 8 or 16 bit numbers.

* ```C++
  uint16_t qSubA_PS(uint16_t x, uint16_t y);
  ```
  Analog unsigned subtraction, subtracting `y` from `x`. If `y > x`, the result is `x - y`, otherwise the result is 0. For unsigned 8 or 16 bit numbers.

## Macros:

Note that, although using a macro feels like using a function, macros are _not_ functions, they are snippets of code that are executed at compile time, replacing the macro with its output. The output can be a fixed value, such as the size of an array, or an entire program expression where the macro fills in the inputs. You can read more about macros [here](https://www.geeksforgeeks.org/macros-and-its-types-in-c-cpp/).

* ```C++
  SIZE(x);
  ```
  Returns the length of an array,`x`. Works for multidimensional arrays, but returns the length of the outer most dimension for the input. ie for an array `x[2][3]`, `SIZE(x)` returns 2, while `SIZE(x[0])` returns 3. 

* ```C++
  maxPS(a, b);
  ```
  Returns the _largest_ of the two arguments, `a` and `b`. 

* ```C++
  minPS(a, b);
  ```
  Returns the _smallest_ of the two arguments, `a` and `b`. 

