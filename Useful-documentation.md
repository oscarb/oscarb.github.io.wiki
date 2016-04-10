Useful documentation during development
=========================================

## Design

### SVG

* https://svgontheweb.com/

**What tag to use when animating SVG:s?**

| | CSS Interactions             | CSS Animations           | SVG Animations (SMIL)          |
|--------------------------------|--------------------------|--------------------------|-----|
| `<img>`                        | No                       | Yes only if inside <svg> | Yes |
| CSS background image           | No                       | Yes only if inside <svg> | Yes |
| `<object>`                     | Yes only if inside <svg> | Yes only if inside <svg> | Yes |
| `<iframe>`                     | Yes only if inside <svg> | Yes only if inside <svg> | Yes |
| `<embed>`                      | Yes only if inside <svg> | Yes only if inside <svg> | Yes |
| `<svg>` (inline)               | Yes                      | Yes                      | Yes |

> Source: [Styling And Animating SVGs With CSS – Smashing Magazine](https://www.smashingmagazine.com/2014/11/styling-and-animating-svgs-with-css/)