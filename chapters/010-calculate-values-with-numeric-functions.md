# Chapter 010 - Calculate Values with Numeric Functions

## Load numeric helpers

Modern Sass provides numeric functions in the `sass:math` module.

```scss
@use "sass:math";

$half: math.div(12px, 2);
$rounded: math.round(2.6);
$up: math.ceil(2.1);
$down: math.floor(2.9);
```

These values are calculated while Sass compiles. The generated stylesheet contains the resulting CSS values.

## Division and units

Use `math.div($a, $b)` for Sass division when you need a numeric result. The slash character is also meaningful in CSS values, so writing `12px / 2` may be preserved as CSS in some contexts.

```scss
@use "sass:math";

.card {
  padding: math.div(24px, 2);
  width: math.percentage(math.div(3, 12));
}
```

The padding is 12px and the width is 25%. Compatible units can be combined. A result may keep a unit, cancel units, or fail if the units cannot be sensibly compared.

## Rounding and bounds

`math.round` rounds to the nearest integer. `math.floor` rounds down, and `math.ceil` rounds up. `math.abs` returns a non-negative magnitude. `math.max` and `math.min` choose a bound.

```scss
@use "sass:math";

$positive: math.abs(-4px);
$largest: math.max(1rem, 20px);
$smallest: math.min(10px, 1rem);
$bounded-gap: math.clamp(0.75rem, 2vw, 1.5rem);
```

For comparisons between values with units, the units must be compatible. A clamp expression is often better left to the browser when viewport size must be considered at runtime.

## Useful numeric helpers

- `math.div(a, b)` divides two numbers.
- `math.percentage(number)` converts a unitless ratio to percent.
- `math.round(number)`, `math.floor(number)`, and `math.ceil(number)` round values.
- `math.abs(number)` returns the absolute value.
- `math.max(...)` and `math.min(...)` choose the largest or smallest number.
- `math.unit(number)` returns a number's unit as a string.
- `math.is-unitless(number)` checks whether a number has a unit.
- `math.random([limit])` returns a pseudorandom integer.

Random values are usually unsuitable for repeatable production styles. Prefer deterministic values for themes and layout.

## Solved exercises

1. **What does `math.div(18px, 3)` return?** 6px.
2. **What does `math.percentage(0.25)` return?** 25%.
3. **What does `math.ceil(3.01)` return?** 4.

## Solved coding challenge: generate a two-column gap token

Create a spacing value equal to one sixth of 24px and a unitless ratio converted to percent.

```scss
@use "sass:math";

$column-gap: math.div(24px, 6);
$column-width: math.percentage(math.div(5, 12));

.grid {
  gap: $column-gap;
  --column-share: #{$column-width};
}
```

The gap compiles to 4px, and the custom property contains 41.66667% (rounded for display by the compiler).

## Check your understanding

Use `sass:math` for compile-time numeric helpers. Prefer `math.div` for numeric division, keep units compatible, and leave calculations to CSS when they depend on runtime viewport or element dimensions.
