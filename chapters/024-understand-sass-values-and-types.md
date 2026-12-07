# Chapter 024 - Understand Sass Values and Types

Sass expressions work with values. Understanding the main value types helps explain how variables, functions, conditions, and generated CSS behave.

## Numbers and units

Numbers can be unitless or carry units such as `px`, `rem`, `%`, `ms`, or `deg`. Sass can calculate compatible values and preserves units in the result.

```scss
$count: 3;
$gap: 1.5rem;
$duration: 180ms;
$rotation: 12deg;
```

Use unit-aware math when combining values. A unitless number and a length can be multiplied, while values with incompatible units cannot always be added meaningfully.

## Strings

Strings can be quoted or unquoted. Quoted strings are useful for text, font names, and values that contain spaces. Unquoted strings are common in identifiers and keywords.

```scss
$font-name: "Study Sans";
$display-mode: flex;
```

In modern code, interpolation is commonly used to compose generated text:

```scss
$name: "primary";
$class: "button-#{$name}";

.#{$class} { cursor: pointer; }
```

Avoid relying on legacy global string functions when the namespaced `sass:string` module provides the operation you need.

## Colors and Booleans

Colors can be written as keywords, hexadecimal values, or color functions. Boolean values are `true` and `false` and are used in conditions and helper functions.

```scss
$ink: #222;
$accent: rebeccapurple;
$is-compact: true;

@if $is-compact { .card { padding: 0.5rem; } }
```

## Null and missing values

`null` represents the absence of a value. A declaration whose value is `null` is omitted from generated CSS.

```scss
$outline-color: null;

.button {
  color: #222;
  border-color: $outline-color;
}
```

The output contains `color`, but no `border-color` declaration. This is useful for optional mixin arguments:

```scss
@mixin card($shadow: null) {
  border: 1px solid #ddd;
  box-shadow: $shadow;
}

.plain-card { @include card; }
.raised-card { @include card(0 0.25rem 1rem #0002); }
```

The first card has no box-shadow declaration. The second includes one.

## Sass truthiness

Only `false` and `null` are false-like in Sass conditions. Values such as `0`, an empty string, and an empty list are truthy. Do not assume JavaScript-style truthiness.

```scss
@if 0 { .zero-is-true { display: block; } }
@if "" { .empty-string-is-true { display: block; } }
@if null { .not-generated { display: block; } }
```

Prefer explicit comparisons such as `$value != null` when checking for an optional value.

## Lists

A list stores an ordered sequence of values. Items can be separated by commas or spaces, and lists may be bracketed.

```scss
$font-stack: "Study Sans", Arial, sans-serif;
$space-pair: 0.5rem 1rem;
$bracketed: [north, east, south, west];
```

Sass functions in `sass:list` can inspect and transform list values. Lists are also used implicitly in many CSS shorthands.

## Maps

A map stores key-value pairs and is useful for named configuration.

```scss
$colors: (
  text: #222,
  surface: #fff,
  accent: #2457d6
);
```

Read values with the namespaced map module:

```scss
@use "sass:map";

.link { color: map.get($colors, accent); }
```

Keys can be strings, numbers, or other Sass values. Use clear, stable keys for design tokens.

## Calculation values

CSS calculation expressions can remain unevaluated by Sass when the browser must finish the computation. They are still Sass values and can be included in declarations or interpolated where needed.

```scss
$content-width: calc(100% - 2rem);

.content { width: $content-width; }
```

See the operators chapter for choosing between compile-time Sass math and browser calculations.

## Inspect types during development

The `sass:meta` module can report the type of a value and format it for inspection.

```scss
@use "sass:meta";

$sample: (small: 0.5rem, large: 2rem);

@debug meta.type-of($sample); // map
@debug meta.inspect($sample);
```

Use `meta.type-of` in a function or mixin when a public API must validate inputs. Use `meta.inspect` in diagnostics to make structured values readable.

## Solved exercises

1. **Which values are false-like in Sass conditions?** Only `false` and `null`.
2. **What happens to a declaration with a `null` value?** Sass omits it from the generated CSS.
3. **What kind of value stores named key-value pairs?** A map.
4. **Is `0` false-like in Sass?** No, zero is truthy.
5. **What can `meta.type-of` tell you about a value?** Its Sass category, such as number, string, list, map, color, Boolean, or null.

## Solved coding challenge: optional card settings

Create a mixin that always sets a background, optionally sets a border, and optionally adds a shadow. Use `null` to omit optional declarations.

```scss
@mixin surface($background, $border: null, $shadow: null) {
  background: $background;
  border: $border;
  box-shadow: $shadow;
}

.plain { @include surface(white); }
.outlined { @include surface(white, 1px solid #ccc); }
.elevated { @include surface(white, 1px solid #ddd, 0 0.25rem 1rem #0002); }
```

Sass omits the null border and shadow declarations for `.plain`. `.outlined` receives only its border, and `.elevated` receives both optional properties.

## Check your understanding

Sass values include numbers, strings, colors, Booleans, null, lists, maps, and calculations. Know which values are truthy, use `null` for optional output, and inspect types when building reusable Sass APIs.
