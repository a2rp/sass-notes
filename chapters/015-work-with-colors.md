# Chapter 015 - Work with Colors

## Load color functions

Sass colors can be adjusted at compile time with functions from `sass:color`.

```scss
@use "sass:color";

$brand: #2855b8;
$soft-brand: color.scale($brand, $lightness: 35%, $space: hsl);
$dark-brand: color.adjust($brand, $lightness: -12%, $space: hsl);
```

`color.adjust` adds or subtracts an amount from a color channel. `color.scale` moves a channel proportionally toward its limit. Scaling is often helpful for creating a softer or stronger variant without exceeding the channel range.

## Change or scale a channel

`color.change` sets a channel to a specific value:

```scss
@use "sass:color";

$less-red: color.change(#d34b42, $red: 150, $space: rgb);
$more-transparent: color.change(#2855b8, $alpha: 0.7, $space: rgb);
```

The available channel depends on the color space. Modern Sass supports color-space-aware operations. When using advanced color spaces, ensure the output is supported by the browsers in the project.

## Mix and derive colors

`color.mix` combines two colors:

```scss
@use "sass:color";

$midpoint: color.mix(white, #2855b8, $weight: 25%);
$complement: color.complement(#2855b8);
$gray: color.grayscale(#2855b8);
$inverted: color.invert(#2855b8);
```

A mix weight controls how much of the first color contributes. Derived colors are convenient for decorative states, but a generated shade is not guaranteed to have sufficient text contrast.

## Use color variables as a palette

```scss
@use "sass:color";

$brand: #2855b8;
$brand-hover: color.scale($brand, $lightness: -18%, $space: hsl);

.button {
  background: $brand;
  color: white;

  &:hover {
    background: $brand-hover;
  }
}
```

Keep the palette in a Sass module and reuse named tokens. Check foreground and background pairs for readable contrast, especially for small text and focus indicators.

## Modern functions and older global names

Older code may call global helpers such as `lighten()` or `darken()`. New Sass code should use namespaced functions such as `color.scale` and `color.adjust`. Module names make intent clearer and avoid relying on deprecated global built-ins.

## Solved exercises

1. **Which module contains color helpers?** `sass:color`.
2. **What is the distinction between adjust and scale?** Adjust adds or subtracts a channel amount; scale moves the channel proportionally toward a limit.
3. **Does a lighter color automatically guarantee accessible text contrast?** No. Check the final foreground and background contrast.

## Solved coding challenge: build a button color set

```scss
@use "sass:color";

$base: #176b55;
$hover: color.scale($base, $lightness: -18%, $space: hsl);
$soft: color.scale($base, $lightness: 82%, $space: hsl);

.button {
  background: $base;
  color: white;

  &:hover {
    background: $hover;
  }
}

.notice {
  border-color: $base;
  background: $soft;
}
```

The button uses a darker hover shade. The notice uses a light tint. The text color still needs a contrast check against both backgrounds.

## Check your understanding

Use the `sass:color` module and prefer scale or adjust over older global helpers. Color functions create compile-time values, but human readability and contrast still need to be checked.
