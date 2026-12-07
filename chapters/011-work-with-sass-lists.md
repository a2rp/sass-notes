# Chapter 011 - Work with Sass Lists

## A list stores an ordered sequence

A Sass list contains values in order. Values can be separated by spaces or commas, and lists can be nested.

```scss
$spaces: 0.25rem 0.5rem 1rem 2rem;
$breakpoints: (small: 36rem, medium: 52rem, large: 70rem);
$font-stack: Arial, Helvetica, sans-serif;
```

The font stack is a comma-separated list. A list can also be bracketed, as in `[a, b, c]`. A single value can still behave like a one-item list in list functions.

## Load list functions

```scss
@use "sass:list";

$colors: red, green, blue;
$first: list.nth($colors, 1);
$position: list.index($colors, green);
$count: list.length($colors);
```

List positions start at 1. `list.index` returns null when the value is not present.

## Build and combine lists

```scss
@use "sass:list";

$base: 0.5rem 1rem;
$more: list.append($base, 1.5rem);
$combined: list.join($base, 2rem 3rem);
```

The separator can affect the result. Use the optional separator argument of `list.join` when you need a specific result format. Sass also has `list.separator($list)` and `list.is-bracketed($list)` for inspecting list structure.

## Generate repeated rules with @each

Lists become useful with control directives:

```scss
$statuses: success, warning, danger;

@each $status in $statuses {
  .badge--#{$status} {
    border-color: $status;
  }
}
```

This creates three rules. For a list of paired values, use a map instead of depending on matching positions across separate lists.

## Be careful with comma and slash separators

Comma-separated lists often represent alternatives, such as font families. Space-separated lists often represent a sequence, such as padding shorthand. Slash-separated values have special CSS meaning, so use Sass's explicit list operations when constructing them.

## Solved exercises

1. **What is the first item in `10px 20px 30px`?** 10px.
2. **What is the length of `red, green, blue`?** 3.
3. **What does `list.index((small, medium, large), medium)` return?** 2.

## Solved coding challenge: create scale utility classes

Generate classes for three known spacing values:

```scss
@use "sass:list";

$steps: 0.25rem, 0.5rem, 1rem;

@for $i from 1 through list.length($steps) {
  .gap-#{$i} {
    gap: list.nth($steps, $i);
  }
}
```

The result includes `.gap-1` with 0.25rem, `.gap-2` with 0.5rem, and `.gap-3` with 1rem.

## Check your understanding

Lists preserve order and have either space, comma, or bracket structure. Use `sass:list` helpers for reading and building them, and use maps when each value needs a descriptive key.
