# Chapter 021 - Write CSS At-Rules with Sass Interpolation

CSS at-rules begin with `@` and control behavior such as responsive layouts, feature support, animations, and font loading. Sass understands many CSS at-rules and lets you nest them inside selectors.

## Nest responsive rules

Nesting a media query inside a selector keeps the responsive declarations next to the base styles.

```scss
.card {
  padding: 1rem;

  @media (min-width: 48rem) {
    padding: 1.5rem;
  }
}
```

Sass moves the nested selector into the media query in the generated CSS. The result is equivalent to writing `.card` inside a top-level `@media` block.

You can also put multiple selectors inside the rule:

```scss
.navigation {
  display: flex;

  @media (max-width: 40rem) {
    flex-direction: column;

    a { padding-block: 0.75rem; }
  }
}
```

## Use `@supports` and `@container`

`@supports` applies styles when the browser supports a CSS feature. `@container` responds to the size of a named or nearest container.

```scss
.layout {
  display: block;

  @supports (display: grid) {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

.product-list { container-type: inline-size; }

.product-card {
  display: block;

  @container (min-width: 35rem) {
    display: grid;
    grid-template-columns: 10rem 1fr;
  }
}
```

These are browser rules. Sass nests and emits them, while the browser evaluates support and container size.

## Use interpolation in at-rule values

Interpolation inserts Sass values into text. It is useful when an at-rule value is built from a variable or loop.

```scss
$breakpoint: 52rem;

@media (min-width: #{$breakpoint}) {
  .page { max-width: 70rem; }
}
```

The interpolation form is especially useful when Sass would otherwise interpret a value as a Sass expression or when constructing part of an identifier.

## Generate keyframe names deliberately

Sass can generate related keyframes and animation declarations from a controlled list.

```scss
$motion-name: fade-in;

@keyframes #{$motion-name} {
  from { opacity: 0; }
  to { opacity: 1; }
}

.toast {
  animation: #{$motion-name} 180ms ease-out both;
}
```

For a small set of variants, interpolation can reduce repetition:

```scss
$directions: left, right;

@each $direction in $directions {
  @keyframes slide-#{$direction} {
    @if $direction == left {
      from { transform: translateX(-1rem); }
    } @else {
      from { transform: translateX(1rem); }
    }
    to { transform: translateX(0); }
  }
}
```

Keep generated names predictable. A library should avoid producing duplicate keyframe identifiers from different files.

## Preserve CSS syntax in special at-rules

Some at-rules have their own syntax or browser-defined values. Sass may need interpolation where a value could be parsed as Sass, and unknown at-rules are generally emitted as CSS.

```scss
@font-face {
  font-family: "Study Sans";
  src: url("study-sans.woff2") format("woff2");
  font-display: swap;
}

@layer reset, base, components;

@layer components {
  .button { border-radius: 0.5rem; }
}
```

Use plain CSS syntax for CSS at-rules. Use Sass-specific directives such as `@mixin`, `@include`, `@use`, and `@function` only for their Sass compile-time behavior.

## Avoid excessive nesting

Nested at-rules are convenient, but deeply nested blocks make generated CSS difficult to trace. Keep a clear base rule and add only the conditions that belong with it.

```scss
.menu {
  display: flex;

  @media (hover: hover) {
    a:hover { text-decoration: underline; }
  }
}
```

If several components share the same media condition, a top-level media block may make the stylesheet easier to scan.

## Solved exercises

1. **Who evaluates whether a media query matches?** The browser, after Sass emits the CSS.
2. **What does `@supports` check?** Whether the browser supports a CSS feature or declaration.
3. **Why interpolate a variable into a keyframe name?** To turn the Sass value into part of the CSS identifier.
4. **What does `container-type: inline-size` enable?** Descendant container queries based on the container's inline size.

## Solved coding challenge: responsive feature card

Create a two-column card only when grid is supported and the container is wide enough. Keep a stacked fallback.

```scss
.feature-list { container-type: inline-size; }

.feature-card {
  display: block;
  padding: 1rem;

  @supports (display: grid) {
    @container (min-width: 32rem) {
      display: grid;
      grid-template-columns: 8rem 1fr;
      gap: 1rem;
    }
  }
}
```

The base card remains stacked. A browser that supports grid and container queries switches to the two-column layout when the container reaches 32rem.

## Check your understanding

Sass organizes and generates the at-rule blocks, but browser CSS rules still run in the browser. Use interpolation only where values must become part of CSS text, and keep generated names and nesting understandable.
