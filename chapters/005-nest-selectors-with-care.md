# Chapter 005 - Nest Selectors with Care

## What nesting means

Sass nesting lets related selectors appear inside a parent rule. Sass expands the nested structure into ordinary CSS selectors.

```scss
.card {
  padding: 1rem;

  h2 {
    margin-top: 0;
  }

  a {
    color: royalblue;
  }
}
```

The generated selectors are `.card h2` and `.card a`. Nesting represents a descendant relationship when no parent selector is used.

## Use the parent selector

The `&` token stands for the complete selector at the current nesting level.

```scss
.button {
  background: royalblue;

  &:hover {
    background: navy;
  }

  &.is-disabled {
    opacity: 0.5;
  }

  &__icon {
    margin-inline-end: 0.5rem;
  }
}
```

These compile to `.button:hover`, `.button.is-disabled`, and `.button__icon`. Without `&`, a nested `.is-disabled` would become a descendant selector, `.button .is-disabled`.

## Nest media rules and context

At-rules can be placed inside a selector to keep responsive changes near the component:

```scss
.sidebar {
  width: 18rem;

  @media (max-width: 48rem) {
    width: 100%;
  }
}
```

Sass moves the selector into the media query in the output. Use this for a small number of component-specific changes. Keep broad page breakpoints in a separate, understandable section if that is clearer.

## Do not mirror all of the HTML

A deeply nested Sass chain often creates selectors that are overly specific:

```scss
.page {
  .content {
    .card {
      .title {
        color: navy;
      }
    }
  }
}
```

This compiles to a selector tied to every wrapper. Prefer the shallow component selector `.card__title` when that is the intended styling hook. Shallow nesting makes reuse and overrides easier.

## Nest properties sparingly

Sass supports nesting some related properties under a shared prefix:

```scss
.example {
  font: {
    family: Arial, sans-serif;
    size: 1rem;
    weight: 600;
  }
}
```

This compiles to `font-family`, `font-size`, and `font-weight`. It is valid, but ordinary declarations may be clearer to beginners and teammates.

## Solved exercises

1. **What does `&:focus-visible` inside `.link` produce?** `.link:focus-visible`.
2. **What does `.menu { a { color: red; } }` produce?** `.menu a { color: red; }`.
3. **Why avoid many levels of nesting?** It creates long, tightly coupled, often more specific selectors.

## Solved coding challenge: style a card and its states

```scss
.product-card {
  border: 1px solid #d4d9e2;
  padding: 1rem;

  &__name {
    margin: 0;
  }

  &:hover {
    border-color: #486dc4;
  }

  &.is-featured {
    border-width: 2px;
  }
}
```

The emitted selectors are `.product-card`, `.product-card__name`, `.product-card:hover`, and `.product-card.is-featured`.

## Check your understanding

Nesting should make relationships clearer. Use `&` for states and joined class names, keep selector depth shallow, and inspect the compiled selector when unsure.
