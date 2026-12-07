# Chapter 001 - Plan a Sass-Powered Style System

## The idea

Sass is a stylesheet language that adds authoring tools to CSS. A Sass compiler reads a source file and writes ordinary CSS that browsers can use. The browser does not need Sass installed.

Think of the workflow as:

```text
styles.scss  ->  Sass compiler  ->  styles.css  ->  browser
```

Sass is useful when a site has repeated colors, spacing, responsive rules, or component patterns. Variables, nesting, mixins, functions, and modules help organize those rules. Sass does not replace CSS knowledge: selectors, the cascade, layout, and browser behavior still work as CSS concepts.

## Two Sass syntaxes

The modern, CSS-friendly syntax is SCSS. It uses braces and semicolons, and its files end in `.scss`:

```scss
$brand: #2457c5;

.notice {
  color: $brand;
  padding: 1rem;
}
```

The indented Sass syntax omits braces and semicolons and uses indentation. Its file ends in `.sass`:

```sass
$brand: #2457c5

.notice
  color: $brand
  padding: 1rem
```

Choose one syntax per file. SCSS is often easier for a beginner who already knows CSS because its rules look familiar.

## What Sass adds

- Variables store reusable values such as colors and spacing.
- Nesting groups related selectors, when kept shallow.
- Mixins package reusable declaration patterns and can accept parameters.
- Functions calculate or transform values.
- Partials and modules split a large stylesheet into smaller files.
- Extend can share selector rules, though mixins are often clearer for component variants.

Example source:

```scss
$space: 1rem;

.card {
  padding: $space;

  &__title {
    margin: 0 0 $space;
  }
}
```

The `&` means the current selector. The nested rule compiles to `.card__title`, not `.card .card__title`.

## Keep the output understandable

Sass is a build-time tool. The output is CSS, so inspect the generated file when a browser result surprises you. Avoid deep nesting and overly clever calculations. A short, explicit stylesheet is easier to debug than a compressed source file.

For a small project, a simple structure could be:

```text
src/
  styles.scss
dist/
  styles.css
```

For a larger project, split source by responsibility, then load modules from one entry file. Keep generated CSS separate from source Sass so it is clear which file should be edited.

## Solved exercises

1. **Does a browser read SCSS directly?** No. Compile SCSS to CSS, then load the CSS file in the page.
2. **Which syntax uses braces and semicolons?** SCSS.
3. **What does `&:hover` mean inside `.button`?** It forms `.button:hover`.

## Solved coding challenge: make a small style token

Create a reusable button rule with one color token and a hover state.

```scss
$button-color: #2457c5;

.button {
  background-color: $button-color;
  color: white;
  padding: 0.65rem 1rem;
  border: 0;
  border-radius: 0.35rem;

  &:hover {
    background-color: #183f96;
  }
}
```

The selector compiles to `.button` and `.button:hover`. The token makes the base color easy to change in one place.

## Check your understanding

Sass source is compiled to CSS. SCSS is brace-based, Sass syntax is indentation-based, and the `&` refers to the enclosing selector. Start with small reusable patterns and keep generated CSS inspectable.
