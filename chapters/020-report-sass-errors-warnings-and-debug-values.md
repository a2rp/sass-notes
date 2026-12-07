# Chapter 020 - Report Sass Errors, Warnings, and Debug Values

Sass diagnostics communicate problems while the stylesheet is being compiled. Use them to catch invalid configuration early and explain how to fix it.

## Stop compilation with `@error`

`@error` prints a message and stops compilation. Use it when continuing would produce incorrect or misleading CSS.

```scss
@use "sass:meta";
@use "sass:map";

@function spacing($steps) {
  @if meta.type-of($steps) != number {
    @error "spacing() expects a number, but received #{meta.inspect($steps)}.";
  }
  @if $steps < 0 {
    @error "spacing() expects a non-negative number.";
  }

  @return $steps * 0.25rem;
}

.card { padding: spacing(4); }
```

`spacing(4)` returns `1rem`. A call such as `spacing("wide")` stops with a message that includes the invalid value.

## Continue with a warning using `@warn`

`@warn` reports a concern but does not stop compilation. Use it for deprecated options or unusual values that are still supported.

```scss
@mixin old-panel-style($legacy: false) {
  @if $legacy {
    @warn "The legacy panel style is enabled. Migrate to the current panel tokens.";
  }

  border-radius: 0.5rem;
  padding: 1rem;
}

.panel { @include old-panel-style(true); }
```

The warning appears in the compiler output and the panel CSS is still generated. Make warnings actionable by stating what is affected and what to do next.

## Inspect a value with `@debug`

`@debug` writes a value to the compiler output. It is useful while developing a mixin or function.

```scss
@use "sass:meta";

$scale: (small: 0.75rem, medium: 1rem, large: 1.5rem);

@debug $scale;
@debug meta.type-of($scale);
@debug meta.inspect(map.get($scale, medium));
```

The compiler reports the map, its type, and the selected value. Remove temporary debugging statements after you understand the result, or keep only messages that serve maintainers.

## Include context in messages

Interpolation inserts values into diagnostic text. `meta.inspect` can make complex Sass values readable.

```scss
@use "sass:map";
@use "sass:meta";

@function token($tokens, $name) {
  @if not map.has-key($tokens, $name) {
    @error "Unknown token #{meta.inspect($name)}.";
  }
  @return map.get($tokens, $name);
}
```

Namespaced built-in functions make their origin clear and avoid relying on older global aliases.

## Pick the right diagnostic

- Use `@error` for invalid inputs that must not generate CSS.
- Use `@warn` when compilation may continue but a project author should correct something.
- Use `@debug` for temporary inspection while developing or troubleshooting Sass.

Do not include secrets, private file paths, or sensitive environment values in diagnostics that may be shared in build logs.

## Solved exercises

1. **Which diagnostic stops compilation?** `@error`.
2. **Does `@warn` prevent CSS generation?** No, compilation normally continues.
3. **Which directive is useful for inspecting a map during development?** `@debug`.
4. **How can a Sass value be inserted into a message?** Use interpolation, for example `#{meta.inspect($value)}`.

## Solved coding challenge: validate a theme name

Accept only the theme names present in a map. Return the selected theme and report an actionable error for unknown names.

```scss
@use "sass:map";
@use "sass:meta";

$themes: (light: #fff, dark: #20242b);

@function theme-color($name) {
  @if not map.has-key($themes, $name) {
    @error "Unknown theme #{meta.inspect($name)}. Choose light or dark.";
  }
  @return map.get($themes, $name);
}

.page { background: theme-color(dark); }
```

The valid call returns `#20242b`. A call with `theme-color(ocean)` stops compilation and tells the author which values are accepted.

## Check your understanding

Good diagnostics prevent silent mistakes. Stop for invalid inputs, warn about supported but discouraged choices, and use debug output to inspect values during development.
