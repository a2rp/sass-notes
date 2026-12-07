# Chapter 018 - Write Reusable Sass Functions

A Sass function receives values, performs compile-time work, and returns a value that can be used in a declaration or another expression. Unlike a mixin, a function does not emit a block of declarations.

## Define a function and return a value

Use `@function` to define a function and `@return` to send its result back to the caller.

```scss
@function double($value) {
  @return $value * 2;
}

.panel { padding: double(0.75rem); }
```

The generated padding is `1.5rem`. Sass evaluates the function during compilation.

## Use required and optional arguments

Arguments are required unless they have a default value. A default makes an argument optional.

```scss
@function fluid-step($base, $factor: 1.25) {
  @return $base * $factor;
}

.title { font-size: fluid-step(1rem); }
.hero-title { font-size: fluid-step(2rem, 1.4); }
```

The first call uses the default factor and returns `1.25rem`. The second returns `2.8rem`.

Call functions with named arguments when it improves clarity:

```scss
$wide-gap: fluid-step($base: 1rem, $factor: 1.5);
```

## Validate inputs

Use `@error` to stop compilation when an input does not meet the function's requirements. This prevents a confusing invalid result from spreading through a design system.

```scss
@use "sass:math";
@use "sass:meta";

@function rem-from-px($pixels, $root-size: 16px) {
  @if meta.type-of($pixels) != number or meta.type-of($root-size) != number {
    @error "rem-from-px expects numeric pixel values.";
  }
  @if math.unit($pixels) != "px" or math.unit($root-size) != "px" {
    @error "Both arguments must use px units.";
  }

  @return math.div($pixels, $root-size) * 1rem;
}

.copy { font-size: rem-from-px(18px); }
```

The result is `1.125rem`. `math.div` makes the intended numeric division explicit:

```scss
@use "sass:math";

@function rem-from-px($pixels, $root-size: 16px) {
  @if math.unit($pixels) != "px" or math.unit($root-size) != "px" {
    @error "Both arguments must use px units.";
  }
  @return math.div($pixels, $root-size) * 1rem;
}
```

Functions should return values of a predictable kind. Document whether a helper expects unitless numbers, lengths, colors, or strings.

## Return values from conditions

Functions can use control flow to select a result.

```scss
@function breakpoint-width($name) {
  @if $name == small { @return 36rem; }
  @if $name == medium { @return 48rem; }
  @if $name == large { @return 72rem; }
  @error "Unknown breakpoint `#{$name}`.";
}

@media (min-width: breakpoint-width(medium)) {
  .layout { max-width: 64rem; }
}
```

An unknown name stops compilation with a helpful message rather than silently producing a broken media query.

## Choose a function or a mixin

Use a function when the caller needs one computed value:

```scss
@function spacing($steps) { @return $steps * 0.25rem; }
.card { gap: spacing(4); }
```

Use a mixin when the reusable unit emits multiple declarations or nested rules:

```scss
@mixin focus-ring {
  outline: 3px solid #246bfd;
  outline-offset: 2px;
}

button:focus-visible { @include focus-ring; }
```

## Solved exercises

1. **What does a Sass function return to its caller?** A value usable in an expression or declaration.
2. **What does `@return` do?** It ends the function and provides its result.
3. **How can a function argument become optional?** Give it a default value in the parameter list.
4. **When should a reusable helper be a mixin instead?** When it needs to emit a group of declarations or nested rules.

## Solved coding challenge: generate a safe spacing token

Write a helper that accepts positive unitless steps and returns a rem value. Reject strings, lengths, and negative values.

```scss
@use "sass:math";
@use "sass:meta";

@function space($steps) {
  @if meta.type-of($steps) != number or not math.is-unitless($steps) or $steps < 0 {
    @error "space() expects a non-negative unitless number.";
  }
  @return $steps * 0.25rem;
}

.toolbar { gap: space(3); }
```

`space(3)` returns `0.75rem`. Calling `space(-1)` or `space(2px)` stops compilation with the error.

## Check your understanding

Keep custom functions small, give arguments clear meanings, validate important assumptions, and return one predictable kind of value. Use a mixin when the goal is to output a set of CSS rules.
