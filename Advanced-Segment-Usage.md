This page covers aspects of segment sets that are not essential for understanding or using segment sets, but may be useful when tackling certain LED configurations. 

## Dummy LEDs:

Sometimes you may have a segment set with segments of multiple lengths, but you'd like them to behave as if they were all the same length. For example, consider the LED shutter shades pictured below. Assume that I've created a segment set that groups the LED rows together as individual segments. The top two rows and the bottom three rows have two different lengths. If I wanted to scroll a pattern horizontally across the shades using the segment set lines, it would be distorted because of the different row lengths. 

To fix this, I need to make the rows all the same length. One method would be to omit the center LEDs from the top two row segments, but then the scroll pattern would jump across the eye bridge. Instead, I can add "dummy" LEDs to the bottom three rows. "Dummy" LEDs are LEDs that the code thinks exist, but don't actually exist in real life. 