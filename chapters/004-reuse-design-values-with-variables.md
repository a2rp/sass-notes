# Chapter 004 - Reuse Design Values with Variables

## What a Sass variable does

A Sass variable stores a value for reuse while Sass compiles the file. Variable names begin with `$`.

```scss
$brand: #2855b8;
$space: 1rem;
$corner: 0.5rem;

.card {
  color: $brand;
  padding: $space;
  border-radius: $corner;
}
```

If a design color changes, update the token once and compile again. Variables can hold colors, numbers with units, strings, lists, maps, booleans, and null.

## Choose clear names

Name tokens by meaning rather than by where they happen to be used:

```scss
$color-text-primary: #182033;
$color-surface-muted: #f3f5f8;
$space-control: 0.75rem;
$font-body: Arial, sans-serif;
```

A meaningful token can be shared by cards, forms, and navigation. Avoid names like `$blue2` when the value represents a design role.

## Sass variables and CSS custom properties

Sass variables are resolved during compilation:

```scss
$gap: 1rem;
.grid { gap: $gap; }
```

CSS custom properties remain in the generated CSS and can change at runtime:

```scss
:root {
  --page-gap: 1rem;
}

.grid {
  gap: var(--page-gap);
}
```

Use Sass variables for compile-time constants. Use CSS custom properties when browser code, themes, or media conditions need to change a value at runtime.

## Scope and defaults

Variables declared inside a style rule are local to that rule's Sass scope:

```scss
.card {
  $card-gap: 1rem;
  padding: $card-gap;
}
```

A default value can be supplied only when a variable has not already been assigned:

```scss
$brand: #2855b8 !default;
```

This is useful in configurable Sass libraries. A consuming stylesheet can set `$brand` before loading a module. Prefer module configuration with `@use ... with (...)` when building a modern library.

## Interpolation

Interpolation inserts a Sass value into a string or identifier:

```scss
$state: "open";

.panel--#{$state} {
  border-color: seagreen;
}
```

This produces `.panel--open`. Interpolation is useful in generated selector names and strings, but ordinary declarations should use variables directly.

## Solved exercises

1. **What is the compiled value of `$space: 1rem; .box { margin: $space; }`?** The margin is `1rem`.
2. **Can a CSS custom property be changed by browser-side code?** Yes. It remains in CSS at runtime.
3. **What does `!default` do?** It sets a value only if the variable does not already have a value.

## Solved coding challenge: build a small token set

Create colors and spacing tokens, then use them in two components.

```scss
$color-ink: #1b2435;
$color-panel: #f4f6fa;
$space-card: 1.25rem;

.card {
  color: $color-ink;
  background: $color-panel;
  padding: $space-card;
}

.notice {
  color: $color-ink;
  padding: $space-card / 2;
}
```

The shared values keep both components consistent. In projects where division is ambiguous, prefer `math.div($space-card, 2)` from the `sass:math` module.

## Check your understanding

Use Sass variables for compile-time design tokens, CSS custom properties for runtime values, and `!default` for configurable defaults. Name variables by their role and keep generated CSS easy to inspect.
