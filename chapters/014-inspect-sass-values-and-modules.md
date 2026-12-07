# Chapter 014 - Inspect Sass Values and Modules

## What introspection means

Introspection lets Sass code inspect values and check whether variables, functions, mixins, or modules exist. Load the helpers from `sass:meta`.

```scss
@use "sass:meta";

$kind: meta.type-of(12px);
$debug-text: meta.inspect((small: 1rem, large: 2rem));
```

`meta.type-of` returns a category such as number, string, color, list, map, bool, or null. `meta.inspect` returns a readable representation useful for diagnostics and generated text.

## Check for available members

```scss
@use "sass:meta";
@use "sass:color";

$has-function: meta.function-exists("scale", $module: "color");
$has-mixin: meta.mixin-exists("card-shell");
$has-local-variable: meta.variable-exists("gap");
```

These checks are useful in configurable Sass libraries that need to support optional hooks. They are rarely needed in a simple stylesheet.

## Work with functions dynamically

A function can be retrieved and called through metadata:

```scss
@use "sass:meta";
@use "sass:math";

$rounder: meta.get-function("round", $module: "math");
$value: meta.call($rounder, 2.7);
```

The value is 3. Dynamic function lookup should be used only when the function really needs to be selected at compile time. A direct call such as `math.round(2.7)` is easier to read when the function is already known.

## Inspect modules

`meta.module-variables` and `meta.module-functions` can inspect public members of a loaded module. This is primarily for library tooling, diagnostics, or generated APIs. Module members are accessed by namespace in normal code, rather than discovered dynamically.

## Avoid debugging output in production

Sass has diagnostic at-rules such as `@debug`, `@warn`, and `@error`. They can print useful messages or stop compilation when an input is invalid.

```scss
@use "sass:meta";

$value: 12px;

@if meta.type-of($value) != number {
  @error "Expected a numeric spacing value.";
}
```

Use validation messages to explain what input was expected. Remove noisy debug messages after the issue is solved. A warning should be specific enough to help a project author correct configuration.

## Solved exercises

1. **What category is returned for `meta.type-of(3rem)`?** number.
2. **What does `meta.inspect((a: 1, b: 2))` help with?** It produces a readable representation of the map.
3. **When is `meta.call` appropriate?** When a function reference must be selected dynamically; direct calls are clearer otherwise.

## Solved coding challenge: validate a spacing token

```scss
@use "sass:meta";

$gap: 1rem;

@if meta.type-of($gap) != number {
  @error "$gap must be a number with a CSS unit.";
}

.card-grid {
  gap: $gap;
}
```

Because $gap is a number, compilation continues and emits a one-rem gap. If it were a string such as "wide", compilation would stop with the helpful error.

## Check your understanding

Introspection is a tool for Sass libraries and validation, not a requirement for everyday styles. Use namespaced `sass:meta` functions and prefer direct, explicit code when the value or function is already known.
