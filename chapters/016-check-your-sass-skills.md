# Chapter 016 - Check Your Sass Skills

This chapter is a self-check across the Sass basics and reusable tools. Try each question before reading its answer. Every answer and challenge solution is included.

## Review questions

1. **What does Sass compile to?** CSS.
2. **Which syntax uses braces and semicolons, SCSS or indented Sass?** SCSS.
3. **Does a browser load an SCSS file as a stylesheet?** No. The browser loads the compiled CSS.
4. **What is the difference between a Sass variable and a CSS custom property?** Sass variables resolve during compilation. CSS custom properties remain in CSS and can change at runtime.
5. **What does `&:hover` inside `.button` produce?** `.button:hover`.
6. **Why keep nesting shallow?** Deep nesting creates long, coupled selectors and can make overrides harder.
7. **Which module rule should new Sass code use to load another file?** `@use`.
8. **What is a partial?** A Sass file, commonly named with a leading underscore, intended to be loaded by another Sass file.
9. **What is the role of `@forward`?** It re-exports selected members as a module's public API.
10. **What does `@include` do?** It inserts the declarations from a mixin at that location.
11. **When is a mixin usually clearer than `@extend`?** When declarations need parameters or should remain in each component's own selector.
12. **Do unused placeholder selectors create output rules?** No. A placeholder beginning with `%` only contributes when extended.
13. **What index does `string.index` use?** String positions begin at 1.
14. **Which module has numeric helpers such as `math.div`?** `sass:math`.
15. **What index does `list.nth` use?** List positions begin at 1.
16. **What is the main benefit of a map over two parallel lists?** Each descriptive key stays directly associated with its value.
17. **What does `selector.nest(".menu", "a")` create?** The descendant selector .menu a.
18. **When should introspection functions be used?** In validation, diagnostics, or reusable library code that truly needs to inspect Sass members.
19. **Does a Sass-generated lighter color guarantee readable contrast?** No. Check the final foreground and background combination.
20. **Should generated CSS or Sass source be edited during normal work?** Edit the Sass source and compile again.

## Review challenge 1: create a compact design system

Create theme tokens, a reusable focus mixin, and a button with hover and keyboard focus states.

### Solution

```scss
@use "sass:color";

$brand: #2855b8;
$space-control: 0.75rem;
$radius-control: 0.4rem;

@mixin visible-focus($ring: #f2a900) {
  outline: 3px solid $ring;
  outline-offset: 2px;
}

.button {
  color: white;
  background: $brand;
  padding: $space-control 1rem;
  border: 0;
  border-radius: $radius-control;

  &:hover {
    background: color.scale($brand, $lightness: -18%);
  }

  &:focus-visible {
    @include visible-focus;
  }
}
```

The palette and measurements are reused values. The mixin keeps the focus treatment consistent, while the selectors remain shallow.

## Review challenge 2: generate named spacing utilities

Use a Sass list to create three gap classes.

### Solution

```scss
@use "sass:list";

$gaps: 0.25rem, 0.5rem, 1rem;

@for $i from 1 through list.length($gaps) {
  .gap-#{$i} {
    gap: list.nth($gaps, $i);
  }
}
```

The output contains `.gap-1`, `.gap-2`, and `.gap-3`, each with its corresponding gap.

## Review challenge 3: render a theme map

Use a map to pair each theme name with its background and text colors.

### Solution

```scss
@use "sass:map";

$themes: (
  light: (background: white, text: #182033),
  dark: (background: #182033, text: white)
);

@each $name, $values in $themes {
  .theme--#{$name} {
    background: map.get($values, background);
    color: map.get($values, text);
  }
}
```

The loop emits one class for each map entry. Both values stay paired under a readable key.

## Review challenge 4: check and compose selector values

Build an active link selector and verify that a broad anchor selector matches it.

### Solution

```scss
@use "sass:selector";

$active-link: selector.append(".link", ".is-active");
$is-anchor: selector.is-superselector("a", "a.link.is-active");

#{$active-link} {
  font-weight: 700;
}
```

The selector value becomes `.link.is-active`. The relationship check is true because every matching element is an anchor.

## A practical review routine

1. Compile the Sass entry file and resolve all compiler errors.
2. Read the generated CSS for selector depth, duplicated declarations, and unexpected values.
3. Confirm the HTML page loads the generated CSS path.
4. Check responsive behavior and keyboard focus in the browser.
5. Recheck text contrast after changing colors.

## Completion checklist

- I can explain how Sass becomes browser-ready CSS.
- I can use variables, shallow nesting, partials, and modules.
- I can choose between mixins, placeholders, and direct CSS.
- I can use string, numeric, list, map, selector, metadata, and color tools in context.
- I can compile and inspect the generated stylesheet.

If an item is uncertain, return to that chapter and repeat its solved challenge with different values.
