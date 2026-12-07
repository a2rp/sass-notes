# Chapter 019 - Use Sass Operators and CSS Calculations

Sass operators combine values while styles compile. CSS calculation functions can preserve work for the browser when the final value depends on the viewport, an element, or another runtime value.

## Arithmetic operators

The main arithmetic operators are addition (`+`), subtraction (`-`), multiplication (`*`), division, and remainder (`%`). Sass calculates compatible numeric values at compile time.

```scss
@use "sass:math";

$space: 8px;
$double-space: $space * 2;
$half-space: math.div($space, 2);
$remainder: 17px % 5px;

.card {
  padding: $double-space;
  border-width: $half-space;
  --remainder: #{$remainder};
}
```

The values are 16px, 4px, and 2px. Prefer `math.div($a, $b)` when numeric division is intended. A slash can also be part of CSS syntax, such as `font: 16px / 1.5 sans-serif` or grid lines, so Sass preserves many slashes as CSS instead of treating them as division.

## Units and compatible values

Sass keeps meaningful units and rejects many incompatible operations.

```scss
@use "sass:math";

$length: 12px + 8px;         // 20px
$ratio: math.div(24px, 6px); // 4
$scaled: 2 * 1rem;           // 2rem
```

Adding `1rem` to `2px` is not generally safe at compile time because the actual pixel size of a rem depends on the browser's root font size. Use a CSS calculation when unlike runtime units must be combined:

```scss
.main {
  width: calc(100% - 2rem);
}
```

## Comparison and Boolean operators

Comparisons produce `true` or `false`: `==`, `!=`, `<`, `<=`, `>`, and `>=`. Boolean operators combine conditions: `and`, `or`, and `not`.

```scss
$compact: true;
$wide: 72rem;

.layout {
  @if $compact and $wide >= 60rem {
    gap: 1rem;
  }
}
```

Use parentheses when a condition mixes several operators. This makes evaluation order obvious to the next reader.

```scss
@if ($mode == dark or $mode == dim) and $contrast == high {
  color: white;
}
```

## Order of operations

Parentheses make the intended sequence explicit. Arithmetic follows standard precedence, so multiplication and division happen before addition and subtraction.

```scss
$result-a: 2 + 3 * 4;   // 14
$result-b: (2 + 3) * 4; // 20
```

Use grouping even when precedence is familiar if it helps a token formula stay readable.

## String concatenation

The `+` operator can join strings and values. Interpolation is often easier to read when inserting a value into a selector, custom property, or generated string.

```scss
$prefix: "icon-";
$name: "search";
$class-name: $prefix + $name;

.#{$class-name} { display: inline-block; }
```

This creates `.icon-search`. Avoid generating large or unpredictable class systems when a clear, explicit selector is more maintainable.

## Browser calculations: `calc`, `min`, `max`, and `clamp`

CSS calculations can combine values that the browser only knows at runtime. Sass can simplify parts of these expressions, while CSS retains the rest.

```scss
.content {
  width: min(100% - 2rem, 70rem);
  padding-inline: clamp(1rem, 4vw, 3rem);
}
```

`min()` chooses the smaller result, `max()` the larger, and `clamp(minimum, preferred, maximum)` keeps the preferred value within the bounds. These are CSS functions, not Sass functions from `sass:math`.

Use `calc()` when the formula is easier to express directly:

```scss
.split-layout {
  --sidebar: 16rem;
  grid-template-columns: var(--sidebar) calc(100% - var(--sidebar));
}
```

CSS custom properties are resolved by the browser, so Sass cannot know their final numeric values. Keep the calculation in CSS.

## Solved exercises

1. **What does `2 + 3 * 4` evaluate to?** 14, because multiplication occurs first.
2. **What is the preferred modern form for compile-time number division?** `math.div(a, b)` from `sass:math`.
3. **Why can `1rem + 2px` be unsuitable for Sass arithmetic?** The browser determines the runtime size of `1rem`, so CSS should combine the values.
4. **Which CSS function keeps a value between a minimum and maximum?** `clamp(minimum, preferred, maximum)`.

## Solved coding challenge: responsive card spacing

Create a compile-time spacing scale and responsive padding that depends on viewport width.

```scss
@use "sass:math";

$base-space: 1rem;
$card-gap: $base-space * 1.5;
$small-gap: math.div($base-space, 2);

.card-grid {
  gap: clamp($small-gap, 2vw, $card-gap);
  padding: calc(1rem + 1vw);
}
```

The minimum gap is 0.5rem, the maximum is 1.5rem, and the preferred gap grows with the viewport. The browser evaluates the CSS-dependent expressions.

## Check your understanding

Use Sass arithmetic for values fully known during compilation. Use CSS calculations for viewport, custom-property, and other browser-dependent values. Add parentheses to make formulas and Boolean conditions easy to inspect.
