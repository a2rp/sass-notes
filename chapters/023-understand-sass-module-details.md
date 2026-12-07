# Chapter 023 - Understand Sass Module Details

The Sass module system lets stylesheets share variables, functions, and mixins through `@use` and `@forward`. Modules make dependencies explicit and help prevent members from leaking into every file.

## Load a module once with `@use`

`@use` loads a stylesheet as a module and gives its public members a namespace. A module is evaluated once per compilation, even if multiple files use it.

```scss
// _tokens.scss
$brand: #2457d6;
$space: 1rem;
```

```scss
// buttons.scss
@use "tokens";

.button {
  color: white;
  background: tokens.$brand;
  padding: tokens.$space;
}
```

The namespace is the file name without its leading underscore and extension. Choose a short custom namespace when helpful:

```scss
@use "tokens" as t;

.button { background: t.$brand; }
```

Avoid `as *` in large projects because it hides where a member comes from and can cause naming collisions.

## Configure a module with `with`

A module variable can be configured when it is declared with `!default`. Configuration is supplied on the first load of that module.

```scss
// _theme.scss
$brand: #2457d6 !default;
$radius: 0.5rem !default;

.theme-preview {
  color: $brand;
  border-radius: $radius;
}
```

```scss
// app.scss
@use "theme" with (
  $brand: #8a35c8,
  $radius: 1rem
);
```

Configuration is a module-level choice. You cannot load the same module again with a different configuration later in the same compilation. Place `@use` rules before style rules and configure a module consistently from one entry point.

## Expose a controlled API with `@forward`

`@forward` makes another module's public members available to files that use the current file. This is useful for building a small library entry point.

```scss
// _tokens.scss
$brand: #2457d6;
```

```scss
// _mixins.scss
@use "tokens";

@mixin focus-ring { outline: 3px solid tokens.$brand; }
```

```scss
// _index.scss
@forward "tokens" show $brand;
@forward "mixins" show focus-ring;
```

```scss
// app.scss
@use "index" as design;

.button {
  color: design.$brand;
  &:focus-visible { @include design.focus-ring; }
}
```

Use `show` or `hide` to define which members form the public API. Prefixes can also prevent names from colliding:

```scss
@forward "colors" as color-*;
```

The forwarded members receive the `color-` prefix in the public API.

## Mark members private

Members whose names begin with `-` or `_` are private to the module. They can support internal implementation without becoming part of the module's public API.

```scss
// _tokens.scss
$_internal-scale: 4;
$space: 1rem;
```

Other modules can use `tokens.$space`, but should not depend on the private `$_internal-scale` member. Private names are a boundary for module users, not a security mechanism.

## Understand partials, index files, and load paths

An underscore-prefixed Sass file is a partial. It is meant to be loaded by another stylesheet rather than compiled as a separate CSS entry point. A folder can expose an `_index.scss` file as a concise module entry point.

```text
styles/
  design/
    _colors.scss
    _spacing.scss
    _index.scss
  app.scss
```

```scss
// app.scss
@use "design";
```

The compiler resolves module URLs relative to the importing file and any configured load paths. Keep URL conventions consistent and avoid ambiguous files with the same name in multiple load paths.

## Place module directives before other rules

`@use` and `@forward` belong at the top of a stylesheet, before ordinary style rules. Organize module imports together so dependencies are visible.

```scss
@use "sass:map";
@use "design/tokens" as tokens;
@forward "design/helpers";

.page { color: map.get(tokens.$colors, text); }
```

Built-in Sass modules use explicit namespaces such as `sass:math`, `sass:map`, and `sass:color`.

## Migrate away from legacy `@import`

Legacy `@import` used global scope and could load the same file repeatedly. The module system improves namespacing and load consistency. Convert shared files into modules, qualify member references, and use `@forward` for a curated package API. Do not mix an old global import strategy with new modules without a deliberate migration plan.

## Solved exercises

1. **What does `@use "tokens"` make available?** Public members under the `tokens` namespace by default.
2. **What does `!default` allow?** A module variable to receive an override through configuration.
3. **What does `@forward` do?** It re-exports selected public members from another module.
4. **Are underscore-prefixed module members public API?** No, they are treated as private implementation details.
5. **Can a module be configured differently after it was first loaded?** No, configuration applies on its first load in that compilation.

## Solved coding challenge: create a design-system entry point

Expose just the spacing map and a button mixin through a library module.

```scss
// _spacing.scss
$space: (small: 0.5rem, medium: 1rem, large: 2rem) !default;
```

```scss
// _buttons.scss
@mixin button-base { display: inline-flex; align-items: center; }
```

```scss
// _index.scss
@forward "spacing" show $space;
@forward "buttons" show button-base;
```

```scss
// app.scss
@use "index" as ui;
@use "sass:map";

.button {
  @include ui.button-base;
  padding: map.get(ui.$space, medium);
}
```

Consumers see only the selected API through `ui`, and can read the map with the namespaced map function.

## Check your understanding

Use `@use` for explicit dependencies, `@forward` to define a public entry point, and private member names for internal details. Configure `!default` values once at the module boundary and keep load paths and module names predictable.
