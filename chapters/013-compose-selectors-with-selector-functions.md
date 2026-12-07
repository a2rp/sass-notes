# Chapter 013 - Compose Selectors with Selector Functions

## Selector values

Sass can parse CSS selector text and represent it as a selector value. The `sass:selector` module provides functions for inspecting and combining those values.

```scss
@use "sass:selector";

$parsed: selector.parse(".card .title");
$children: selector.nest(".card", ".title");
$combined: selector.unify(".notice", ".notice--wide");
```

Selector functions operate during compilation. They are mainly useful in reusable frameworks and advanced mixins. For ordinary component styles, a direct selector is usually clearer.

## Important selector functions

- `selector.parse(text)` parses selector text.
- `selector.nest(selectors...)` nests selectors, similar to writing descendant relationships.
- `selector.append(selectors...)` joins selectors without adding a descendant combinator.
- `selector.unify(a, b)` returns a selector matching elements that satisfy both, or null if they cannot be unified.
- `selector.extend(selector, extendee, extender)` applies selector extension logic.
- `selector.replace(selector, original, replacement)` replaces a selector portion.
- `selector.simple-selectors(selector)` returns the simple selectors in a compound selector.
- `selector.is-superselector(super, sub)` checks whether one selector matches everything another selector matches.

Use the `sass:selector` namespace so these functions are distinguishable from ordinary CSS syntax.

## Nest versus append

`selector.nest` inserts a descendant relationship:

```scss
@use "sass:selector";

$child: selector.nest(".menu", "a");
// .menu a
```

`selector.append` combines selector components:

```scss
@use "sass:selector";

$state: selector.append(".button", ".active");
// .button.active
```

This difference matters. A descendant selector targets a nested element. An appended selector targets one element that has both classes.

## Test relationships

`selector.is-superselector` can answer whether a selector is broader than another:

```scss
@use "sass:selector";

$matches: selector.is-superselector("a", ".nav a");
// true
```

Every link inside the nav selector is also an anchor, so the test returns true. Use such checks when a library needs to validate selectors, not as a replacement for reading ordinary CSS.

## Solved exercises

1. **What relation does `selector.nest(".list", "li")` create?** The descendant selector .list li.
2. **What relation does `selector.append(".button", ".active")` create?** The compound selector .button.active.
3. **Can two selectors be unified when they require conflicting element types?** No. The result is null.

## Solved coding challenge: create a state selector

Use selector functions to create a descendant selector for a disabled control inside a form and a compound selector for an active link.

```scss
@use "sass:selector";

$form-disabled: selector.nest(".form", ".control:disabled");
$link-active: selector.append(".link", ".is-active");

#{$form-disabled} {
  cursor: not-allowed;
  opacity: 0.6;
}

#{$link-active} {
  font-weight: 700;
}
```

The generated selectors are `.form .control:disabled` and `.link.is-active`. Interpolation inserts selector values into the stylesheet.

## Check your understanding

Selector functions manipulate selector values, not DOM elements. Use `nest` for a descendant relationship and `append` for one element matching joined selectors. Keep this advanced feature isolated behind clear abstractions.
