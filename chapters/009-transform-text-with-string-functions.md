# Chapter 009 - Transform Text with String Functions

## Load string tools

Modern Sass exposes built-in string helpers through the `sass:string` module.

```scss
@use "sass:string";

$label: "Primary Action";

.button::after {
  content: string.to-lower-case($label);
}
```

The function returns `"primary action"`. Keeping the module namespace makes it clear where the function comes from.

## Useful string functions

- `string.quote($value)` returns a quoted string.
- `string.unquote($value)` removes string quotes where appropriate.
- `string.to-upper-case($value)` and `string.to-lower-case($value)` change letter case.
- `string.length($value)` returns the number of characters.
- `string.index($string, $substring)` returns the 1-based position, or null if absent.
- `string.insert($string, $insert, $index)` inserts text at a 1-based position.
- `string.slice($string, $start-at, $end-at: -1)` returns part of a string.
- `string.unique-id()` creates a unique Sass-generated identifier fragment.

Function names use modern module-style names. Older Sass code may use global string function names. New code should use module functions to avoid global namespace ambiguity.

## Examples

```scss
@use "sass:string";

$word: "sass";

.demo {
  text-transform: string.to-upper-case($word);
  --length: #{string.length($word)};
  --first-two: #{string.slice($word, 1, 2)};
  --index: #{string.index("learn sass", "sass")};
}
```

Interpolation is needed when inserting a Sass number into a CSS custom property value as text. The string index in the last declaration is 7 because Sass string positions start at 1.

## Build class names carefully

Sass can construct selector names:

```scss
$size: "large";

.button--#{$size} {
  font-size: 1.125rem;
}
```

This is useful for a known set of generated variants. Avoid generating many classes dynamically when ordinary explicit selectors would be easier to maintain.

## Solved exercises

1. **What does string.length("cat") return?** The number 3.
2. **What does string.index("green-blue", "blue") return?** 7.
3. **What does string.to-upper-case("go") return?** `"GO"`.

## Solved coding challenge: create a normalized utility label

Input label: `"Quiet Mode"`. Produce an uppercase label and its length in CSS custom properties.

```scss
@use "sass:string";

$label: "Quiet Mode";

.utility::before {
  content: string.to-upper-case($label);
}

.utility {
  --label-length: #{string.length($label)};
}
```

The pseudo-element content is `"QUIET MODE"`, and the custom property becomes `10`.

## Check your understanding

Load `sass:string` with `@use`. Functions such as `string.length` and `string.slice` operate at compile time. Remember that positions start at 1, and use interpolation when a Sass result must become part of a CSS text value.
