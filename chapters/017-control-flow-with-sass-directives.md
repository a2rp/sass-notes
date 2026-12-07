# Chapter 017 - Make Styles Conditional with Sass Flow Control

Flow-control directives let Sass generate styles from conditions and collections. They run when Sass compiles, so they can create repeated selectors or choose declarations before the browser receives the CSS.

## Choose a style with `@if`

`@if` includes a block when its condition is true. `@else if` checks another condition, and `@else` provides a fallback.

```scss
$theme: dark;

.panel {
  @if $theme == dark {
    color: #f7f7f7;
    background: #20242b;
  } @else {
    color: #20242b;
    background: #fff;
  }
}
```

Only the selected declarations are emitted. Conditions can compare values or use Boolean operators such as `and`, `or`, and `not`.

```scss
$density: comfortable;
$contrast: high;

.button {
  @if $density == compact and $contrast == high {
    padding: 0.4rem 0.7rem;
  } @else if $contrast == high {
    padding: 0.65rem 1rem;
  } @else {
    padding: 0.8rem 1.2rem;
  }
}
```

## Repeat over a list with `@each`

Use `@each` when each item should create a related rule. Interpolation inserts a Sass value into a selector or property name.

```scss
$sizes: small, medium, large;

@each $size in $sizes {
  .text-#{$size} {
    font-size: if($size == small, 0.875rem, if($size == medium, 1rem, 1.25rem));
  }
}
```

For design tokens, a map often makes the label and value clearer:

```scss
$spaces: (small: 0.5rem, medium: 1rem, large: 1.5rem);

@each $name, $value in $spaces {
  .gap-#{$name} { gap: $value; }
}
```

This generates `.gap-small`, `.gap-medium`, and `.gap-large` rules.

## Count with `@for`

`@for` is useful when the sequence is numeric. `through` includes the ending number; `to` stops before it.

```scss
@for $step from 1 through 4 {
  .level-#{$step} { z-index: $step; }
}
```

The loop creates four rules. The `to` version below creates only steps 1, 2, and 3:

```scss
@for $column from 1 to 4 {
  .column-#{$column} { grid-column: span $column; }
}
```

Use explicit bounds and keep generated CSS small. A loop that generates hundreds of selectors can make the output harder to maintain.

## Repeat while a condition remains true

`@while` repeats until its condition becomes false. Always update the value used by the condition so the loop terminates.

```scss
$index: 1;

@while $index <= 3 {
  .indent-#{$index} { margin-left: $index * 0.5rem; }
  $index: $index + 1;
}
```

This creates three indentation classes. If `$index` were never increased, Sass would continue looping and fail to finish compilation. Prefer `@each` or `@for` when they express the task more directly.

## Scope and generated CSS

Loop variables are local to the flow-control block in modern Sass. Declarations inside a loop still belong to the surrounding selector if the loop is nested there.

```scss
.card {
  @each $side in top, right, bottom, left {
    border-#{$side}-width: 1px;
  }
}
```

The result is four border-width declarations in `.card`, not four new selectors.

## Solved exercises

1. **Which directive is best for creating one class per item in a map?** `@each`.
2. **Does `@for $i from 1 through 3` include 3?** Yes, it iterates over 1, 2, and 3.
3. **What must an `@while` loop do to avoid running forever?** Change a value so its condition eventually becomes false.
4. **What does `@else` do?** It provides declarations when preceding conditions do not match.

## Solved coding challenge: create spacing utilities

Create three margin utility classes from a map. The solution below generates `.space-1`, `.space-2`, and `.space-3`.

```scss
$spacing: (1: 0.25rem, 2: 0.5rem, 3: 1rem);

@each $step, $value in $spacing {
  .space-#{$step} { margin-bottom: $value; }
}
```

## Check your understanding

Use `@if` to choose among alternatives, `@each` to visit collection items, and `@for` for a known numeric sequence. Reach for `@while` only when the stopping condition is clearer than a fixed range. Check the compiled CSS to ensure the generated rules are intentional.
