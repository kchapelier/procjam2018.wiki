# Changelogs

## [1.1.0 (2018-11-22)](https://github.com/kchapelier/procjam2018/tree/1.1.0)

 * **Add:** *Normal Blur* node
 * **Add:** *Normal Rotate* node
 * **Add:** *Normal Invert* node
 * **Add:** *Normal Tweak* node
 * **Add:** *Normal Blend* node
 * **Fix:** It is possible for the *Shape* node to output value out of the [0, 1] range when using additive blending

## [1.0.1 (2018-11-17)](https://github.com/kchapelier/procjam2018/tree/1.0.1)
 
 * **Add:** Exposes the kernel size of the *Gaussian blur* node as a parameter
 * **Fix:** *Gaussian blur* node does not tile vertically
 * **Fix:** *Value noise* (normal and fractal) produces artifact with high "deform amount" and low "smoothness"
 * **Fix:** The "fine details" parameter of the *Height to normal* node reintroduces more details when its values is goes under 0.25
 * **Fix:** Remaining occurrences of "TexTool"
 * **Fix:** Incorrect in-app Github link

## 1.0.0 (2018-11-11)

 * First release