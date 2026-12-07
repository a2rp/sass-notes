# Chapter 006 - Organize Sass with Partials and Modules

## Split styles into partial files

A partial is a Sass file intended to be loaded by another Sass file rather than compiled as a standalone output. Its name begins with an underscore.

```text
src/
  styles.scss
  _tokens.scss
  _buttons.scss
```

A partial is still Sass source. The underscore is a naming convention used by the compiler to distinguish partials.

## The modern module system

Use `@use` to load a module. The module's members are namespaced by its file name:

```scss
// _tokens.scss
$brand: #2855b8;
$space: 1rem;
```

```scss
// styles.scss
@use "tokens";

.button {
  color: white;
  background: tokens.$brand;
  padding: tokens.$space;
}
```

The module path is relative to the current Sass file. The extension and leading underscore are normally omitted. Namespacing makes the origin of a value explicit and avoids accidental name collisions.

A namespace can be chosen:

```scss
@use "tokens" as theme;

.title { color: theme.$brand; }
```

Use `as *` only for a small, controlled module where collisions are unlikely. Namespaces are safer for growing projects.

## Configure a module

A library can expose defaults that a project configures at load time:

```scss
// _theme.scss
$brand: royalblue !default;
$radius: 0.4rem !default;
```

```scss
// main.scss
@use "theme" with (
  $brand: darkslateblue,
  $radius: 0.75rem
);

.button {
  background: theme.$brand;
  border-radius: theme.$radius;
}
```

The configured variables must be marked with `!default` in the module.

## Share a public API with @forward

A file can re-export members from another module:

```scss
// _index.scss
@forward "tokens";
@forward "buttons";
```

Another file can load that API:

```scss
@use "index" as ui;

.button { background: ui.$brand; }
```

This lets a library choose which members it exposes and keeps internal files private.

## Understand the older @import syntax

Older Sass projects may contain `@import "tokens";`. The import syntax shares members in a global Sass scope, can load the same file more than once, and is deprecated in modern Sass. Prefer `@use` and `@forward` for new work. If maintaining an older codebase, migrate carefully and check the generated CSS because load order and variable scope can affect output.

## Solved exercises

1. **How do you refer to `$brand` loaded from `tokens`?** As `tokens.$brand`.
2. **What does the underscore in `_tokens.scss` indicate?** It is a partial intended to be loaded by another Sass file.
3. **Which system should new Sass code use: `@import` or `@use`?** Use `@use`, with `@forward` when you need a public module API.

## Solved coding challenge: create a theme module

```scss
// _theme.scss
$accent: #176b55 !default;
$space: 1rem !default;
```

```scss
// app.scss
@use "theme" with ($accent: seagreen);

.alert {
  border-color: theme.$accent;
  padding: theme.$space;
}
```

The project configures the accent while retaining the module's default spacing. The compiled rule uses the chosen color and spacing values.

## Check your understanding

Partials keep related source together. `@use` loads modules with a namespace, `@forward` exposes a deliberate API, and `@import` is a legacy approach to migrate from in new Sass code.
