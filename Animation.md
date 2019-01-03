[Official docs](https://framer.com/getstarted/guides/prototype#animate)

## Customising Bezier animation curves
Framer provides some good defaults:
- `Bezier.ease`
- `Bezier.easeIn`
- `Bezier.easeOut`
- `Bezier.easeInOut`

These are cousins of traditional easing functions. That means you can take CSS values from elsewhere, wrap them in quotes (so they're a string), and use them in Framer. I like [easings.net](http://easings.net) and [cubic-bezier.com](http://cubic-bezier.com).

An example:
I want to use the _easeInBack_ preset from [easings.net](https://easings.net/#easeInBack). The CSS value they give us is:

```
cubic-bezier(0.6, -0.28, 0.735, 0.045)
```

In Framer I can include this as:

```
curve: "cubic-bezier(.42,0,.58,1)"
```