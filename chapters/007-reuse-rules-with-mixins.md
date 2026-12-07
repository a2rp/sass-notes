# Chapter 007 - Reuse Rules with Mixins

## What a mixin is

A mixin is a named bundle of Sass declarations. Define it with `@mixin` and insert it with `@include`.

```scss
@mixin soft-panel {
  border: 1px solid #d6dce6;
  border-radius: 0.5rem;
  padding: 1rem;
}

.card {
  @include soft-panel;
}
```

The compiler places the mixin declarations inside the selector. Mixins are useful when several components need the same declarations but should remain separate selectors in CSS.

## Pass parameters

Parameters make a mixin reusable with different values:

```scss
@mixin pill($background, $foreground: white) {
  background: $background;
  color: $foreground;
  border-radius: 999px;
  padding: 0.25rem 0.75rem;
}

.tag {
  @include pill(#2457b8);
}

.tag--quiet {
  @include pill(#e8edf5, #243047);
}
```

The first parameter is required. The second has a default value, so callers can omit it. Named arguments improve readability when a mixin has several parameters:

```scss
@include pill($foreground: #243047, $background: #e8edf5);
```

## Variable arguments

A mixin can accept a variable number of values with a rest parameter. Use this sparingly because long argument lists are difficult to understand.

```scss
@mixin shadow-stack($shadows...) {
  box-shadow: $shadows;
}

.dialog {
  @include shadow-stack(0 2px 6px #0002, 0 12px 30px #0001);
}
```

## Content blocks

A mixin can accept a caller-provided block with `@content`. This is useful for wrapping component rules in a media query or other context.

```scss
@mixin at-wide {
  @media (min-width: 60rem) {
    @content;
  }
}

.card-grid {
  display: grid;
  @include at-wide {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

The content block is emitted inside the media query.

## Mixins or extend?

Use a mixin when a component needs reusable declarations, perhaps with parameters. This duplicates declarations in the generated CSS but keeps selectors independent. Use `@extend` only when selectors truly represent the same semantic kind of element and shared selector grouping is desirable.

Avoid a mixin that copies a large, inflexible block everywhere. Break it into small pieces or use a CSS custom property when the browser must choose a value at runtime.

## Solved exercises

1. **Which at-rule defines a mixin?** `@mixin`.
2. **Which at-rule inserts one?** `@include`.
3. **What does a default parameter allow?** A caller can omit that argument and use the default value.

## Solved coding challenge: reusable focus and button styles

```scss
@mixin focus-ring($color: #2862c8) {
  outline: 3px solid $color;
  outline-offset: 2px;
}

@mixin action-button($background, $foreground: white) {
  background: $background;
  color: $foreground;
  border: 0;
  padding: 0.7rem 1rem;

  &:focus-visible {
    @include focus-ring;
  }
}

.button-primary {
  @include action-button(#2457b8);
}

.button-muted {
  @include action-button(#e7ebf2, #243047);
}
```

The mixin parameters vary the colors. The nested focus selector compiles independently for each button class.

## Check your understanding

Mixins package declarations for reuse. Parameters customize them, defaults make common calls shorter, and `@content` lets a caller supply nested rules. Keep mixins small and purposeful.
