# Chapter 012 - Organize Tokens with Maps

## What a Sass map stores

A map associates keys with values. It works well for related named settings such as colors, breakpoints, or component sizes.

```scss
$colors: (
  brand: #2855b8,
  ink: #182033,
  surface: #f3f5f8
);
```

Each key-value pair is separated by a colon, and pairs are separated by commas. Map keys can be strings, numbers, or other Sass values.

## Read and inspect a map

Load the map helpers with `@use "sass:map"`.

```scss
@use "sass:map";

$brand-color: map.get($colors, brand);
$has-ink: map.has-key($colors, ink);
$all-color-names: map.keys($colors);
$all-color-values: map.values($colors);
```

`map.get` returns null if the key is missing. Use `map.has-key` when the missing-key case should be handled explicitly.

## Update and combine maps

```scss
@use "sass:map";

$colors: (brand: royalblue, ink: #182033);
$updated: map.set($colors, brand, darkslateblue);
$extra: map.merge($colors, (success: seagreen));
$without-ink: map.remove($colors, ink);
```

`map.merge` combines top-level keys. Newer Sass also provides deep map operations for nested structures. For a beginner, prefer maps with a simple shape until the project needs deeper configuration.

## Use a map to generate component variants

```scss
$button-colors: (
  primary: #2855b8,
  danger: #a32632,
  quiet: #e8edf5
);

@each $name, $color in $button-colors {
  .button--#{$name} {
    background: $color;
  }
}
```

Sass's `@each` receives both the key and value. The map keeps each variant name paired with its color without relying on two separate lists staying in sync.

## Maps as design tokens

A nested map can group settings:

```scss
$theme: (
  light: (
    background: white,
    text: #182033
  ),
  dark: (
    background: #182033,
    text: white
  )
);
```

For simple beginner code, nested map access can be verbose. Extract clear variables or write a small helper only after the repeated access pattern is understood.

## Solved exercises

1. **What value does `map.get((brand: navy), brand)` return?** navy.
2. **How do you check for a `danger` key?** `map.has-key($map, danger)`.
3. **Why is a map preferable to separate names and color lists?** It keeps each name paired directly with its corresponding value.

## Solved coding challenge: produce theme classes

```scss
$themes: (
  light: (background: white, text: #182033),
  dark: (background: #182033, text: white)
);

@each $name, $values in $themes {
  .theme--#{$name} {
    background: map-get($values, background);
    color: map-get($values, text);
  }
}
```

A modern module-based version should load `sass:map` and use `map.get($values, background)` and `map.get($values, text)` inside the loop. Each theme produces a class with the appropriate foreground and background.

## Check your understanding

Maps give meaningful names to values. Use `sass:map` functions to query or update keys, and use `@each` to generate variants while keeping each key paired with its value.
