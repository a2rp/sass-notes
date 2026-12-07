# Chapter 002 - Understand Sass and SCSS

## Sass and CSS have different jobs

CSS describes how a browser should present a document. Sass is a language for writing stylesheets with extra authoring features. A compiler transforms Sass into CSS before the browser loads the page.

```scss
$ink: #182033;

body {
  color: $ink;
}
```

The compiled CSS is:

```css
body {
  color: #182033;
}
```

The browser sees only CSS. Sass variables and other Sass-only syntax do not survive compilation as Sass instructions.

## SCSS and indented Sass

SCSS uses CSS-style braces and semicolons. A file uses `.scss`:

```scss
.panel {
  border: 1px solid #ccd2df;
  padding: 1rem;
}
```

Indented Sass uses indentation instead of braces and semicolons. A file uses `.sass`:

```sass
.panel
  border: 1px solid #ccd2df
  padding: 1rem
```

The two formats express the same rules. Do not mix their syntax in a single file. SCSS is a practical starting point because valid CSS is generally valid SCSS.

## Sass features in context

### Variables

```scss
$surface: #f5f7fb;

.page {
  background: $surface;
}
```

### Nesting

```scss
nav {
  a {
    text-decoration: none;
  }
}
```

This produces `nav a`. Nest only when it reflects a real relationship; deep nesting can create selectors that are hard to override.

### Reusable rules

```scss
@mixin focus-ring {
  outline: 3px solid #7aa7ff;
  outline-offset: 2px;
}

button:focus-visible {
  @include focus-ring;
}
```

Mixins are Sass constructs. The compiled stylesheet contains the declarations, not an `@mixin` definition.

## Sass values and CSS values

Sass can calculate compatible numeric values at compile time:

```scss
$base: 0.75rem;
.stack { gap: $base * 2; }
```

Some expressions are meant for the browser, such as `calc(100% - 2rem)`. Keep CSS functions intact when the browser must calculate a value from runtime dimensions.

## A first compile

With a Sass compiler installed, a basic compile command can transform one input file to one output file:

```sh
sass src/main.scss dist/main.css
```

The input is the file you edit. The output is what the HTML page should load. The compiler reports syntax errors with a location so you can fix the source.

## Solved exercises

1. **Will a browser understand `$surface` in a stylesheet?** No. The compiler replaces Sass variables before the browser receives CSS.
2. **Can SCSS contain ordinary CSS declarations?** Yes. SCSS is CSS-compatible syntax with additional features.
3. **What does `.menu { a { color: navy; } }` compile to?** `.menu a { color: navy; }`.

## Solved coding challenge: compile a theme rule mentally

Given:

```scss
$accent: teal;
.tag {
  color: $accent;
  &.is-new { font-weight: 700; }
}
```

The result is:

```css
.tag { color: teal; }
.tag.is-new { font-weight: 700; }
```

The `&` joins `.is-new` to `.tag`; it does not add a descendant space.

## Check your understanding

Sass is compiled ahead of browser use. SCSS uses familiar CSS punctuation, while indented Sass relies on indentation. Variables, nesting, and mixins make authoring more expressive, but the final artifact remains CSS.
