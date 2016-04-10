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

### Boilkerplates

poole/poole: The Jekyll Butler.
https://github.com/poole/poole

plusjade/jekyll-bootstrap: The quickest way to start and publish your Jekyll powered blog. 100% compatible with GitHub pages.
https://github.com/plusjade/jekyll-bootstrap/

octopress/.themes/classic/source at master · imathis/octopress
https://github.com/imathis/octopress/tree/master/.themes/classic/source