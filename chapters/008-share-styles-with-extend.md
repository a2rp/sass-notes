# Chapter 008 - Share Styles with @extend

## What extend does

`@extend` tells Sass that one selector should share the rules of another selector. Sass combines selectors in the generated CSS.

```scss
.message {
  border: 1px solid #b8c3d4;
  padding: 1rem;
}

.message-success {
  @extend .message;
  border-color: seagreen;
}
```

The output groups the selectors that share declarations. This is different from a mixin, which copies declarations into each included selector.

## Placeholder selectors

A placeholder selector begins with `%` and does not produce a CSS rule by itself.

```scss
%surface {
  border: 1px solid #cbd2de;
  border-radius: 0.5rem;
  padding: 1rem;
}

.card {
  @extend %surface;
}

.notice {
  @extend %surface;
  background: #f4f7fc;
}
```

Only the extending selectors appear in the final CSS. A placeholder is useful for a small internal style shared by related components.

## Why extend needs care

Extend changes selector grouping. If an extended selector appears inside complex nesting or across distant modules, Sass may produce long selector lists that are hard to predict. Extending a class can also make unrelated selectors share output rules.

Use extend when the relationship is truly shared and easy to explain. Prefer a mixin when you need parameters, when declarations should stay local to each component selector, or when selector merging would surprise a reader.

Do not use extend as a generic substitute for component composition. The generated CSS is the result to inspect.

## Mixin and extend comparison

| Need | Better starting point |
| --- | --- |
| Reusable declarations with values | Mixin |
| Same semantic rule shared by related selectors | Placeholder plus extend |
| Runtime theme value | CSS custom property |
| A single rule used once | Write the rule directly |

## Solved exercises

1. **Does an unused `%placeholder` create a CSS selector?** No.
2. **How does extend differ from include?** Extend groups selectors; include emits declarations in the including rule.
3. **Why can extending a distant selector be risky?** It can create unexpected or complex selector lists.

## Solved coding challenge: create reusable status surfaces

```scss
%status-surface {
  border: 1px solid currentColor;
  border-radius: 0.4rem;
  padding: 0.75rem 1rem;
}

.status-success {
  @extend %status-surface;
  color: #176b43;
}

.status-warning {
  @extend %status-surface;
  color: #885500;
}
```

The placeholder itself is absent from CSS. Both status classes receive the shared surface declarations, while each keeps its own color.

## Check your understanding

Use `@extend` to share selector rules only when the semantic relationship is real. A placeholder avoids a standalone base rule. Use a mixin for flexible declaration reuse and verify the selector groups that Sass emits.
