# Chapter 022 - Control Output with `@at-root`

`@at-root` tells Sass to emit a rule outside its current selector nesting. It is an advanced escape hatch for cases where nested source code is convenient but the generated selector must be at the stylesheet root.

## Understand the nesting problem

Sass combines nested selectors. This can be useful, but sometimes it creates an unwanted descendant selector.

```scss
.component {
  .theme-dark {
    .component__title { color: white; }
  }
}
```

This compiles to `.component .theme-dark .component__title`. If the desired selector is `.theme-dark .component__title` without the outer `.component`, use `@at-root`.

```scss
.component {
  @at-root .theme-dark & {
    .component__title { color: white; }
  }
}
```

The `&` is replaced with `.component`, and `@at-root` prevents the outer selector from being added again. The result is `.theme-dark .component .component__title`.

## Emit a selector beside its component

A common use is creating a modifier or context selector from a nested component rule.

```scss
.button {
  padding: 0.75rem 1rem;

  @at-root .toolbar & {
    margin-inline: 0.25rem;
  }
}
```

The generated selector is `.toolbar .button`. The source stays beside the button styles, while the resulting rule is not nested under `.button` itself.

Use `@at-root` sparingly. If a normal top-level rule is clearer, prefer that instead.

## Control whether at-rules stay with the output

By default, `@at-root` removes selector nesting while retaining surrounding CSS at-rules. The `with` and `without` options can explicitly include or exclude categories.

```scss
.panel {
  @media (min-width: 48rem) {
    @at-root (without: media) {
      .large-panel { max-width: 60rem; }
    }
  }
}
```

Here the output is lifted out of the media query as well. This is specialized behavior, so use it only when the generated CSS must not remain responsive.

To lift from selector nesting but keep media context, use the normal form:

```scss
.panel {
  @media (min-width: 48rem) {
    @at-root .wide-panel { max-width: 60rem; }
  }
}
```

The `.wide-panel` rule remains inside the media query, but is not combined with `.panel`.

## Combine `@at-root` with interpolation carefully

It can be useful when a controlled prefix or generated selector is needed.

```scss
$state: selected;

.tab {
  @at-root [aria-current="#{$state}"] & {
    font-weight: 700;
  }
}
```

The selector becomes `[aria-current="selected"] .tab`. Keep interpolated selector values constrained to known names or validated inputs.

## Prefer simpler structure when possible

Before using `@at-root`, ask whether moving the rule to a top-level location would be easier to understand. Excessive use can hide the relationship between source nesting and generated CSS.

```scss
// Often clearer than a deeply nested escape:
.card { padding: 1rem; }
.page--compact .card { padding: 0.5rem; }
```

Use `@at-root` when keeping related source together materially helps maintenance and the compiled selector is verified.

## Solved exercises

1. **What does `@at-root` change?** It controls whether the current rule is emitted outside the current nesting context.
2. **What selector does `.toolbar &` create inside `.button`?** `.toolbar .button`.
3. **Does default `@at-root` necessarily remove a surrounding media query?** No. It generally removes selector nesting while preserving surrounding at-rules.
4. **When is a top-level selector preferable?** When it expresses the intended CSS more clearly than an escape directive.

## Solved coding challenge: add a global active state

Keep the state styles near the component source, but emit the active selector at the root with the component as a descendant.

```scss
.menu-item {
  padding: 0.5rem 0.75rem;

  @at-root .is-active & {
    color: white;
    background: #2457d6;
  }
}
```

The compiled selector is `.is-active .menu-item`, which lets a state class on a parent activate the menu item styles.

## Check your understanding

`@at-root` gives precise control over selector and at-rule nesting. Use it for a specific output requirement, inspect the compiled CSS, and choose a plain top-level rule when that communicates the relationship better.
