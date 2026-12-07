# Chapter 025 - Compile Sass in Project Builds

Writing SCSS is only one part of using Sass. A project also needs a repeatable way to compile source files into CSS during development and production builds.

## Compile an entry point

Compile the stylesheet that imports or uses the rest of the project. Partial files are dependencies, not separate output entry points.

```text
src/
  styles/
    _tokens.scss
    _buttons.scss
    app.scss
public/
  css/
```

```scss
// src/styles/app.scss
@use "tokens";
@use "buttons";

body { color: tokens.$text; }
```

Run the Sass command-line compiler with an input and output path:

```sh
sass src/styles/app.scss public/css/app.css
```

For development, watch the input file or directory and recompile when a source changes:

```sh
sass --watch src/styles:public/css
```

The compiler processes dependencies of the entry point. Keep only files intended as independent stylesheets as entry points.

## Choose an output style

Expanded CSS is easier to inspect during development. Compressed CSS removes formatting whitespace for production delivery.

```sh
sass --style=expanded src/styles/app.scss public/css/app.css
sass --style=compressed src/styles/app.scss public/css/app.min.css
```

Compression changes formatting, not the meaning of the stylesheet. A production build should also use the project's normal CSS validation and packaging steps.

## Use source maps for debugging

Source maps connect generated CSS locations back to the original Sass source. They are useful when browser developer tools show a compiled stylesheet.

The compiler generates source maps by default for emitted CSS files. Use `--no-source-map` when the build should not generate them:

```sh
sass --no-source-map src/styles/app.scss public/css/app.css
```

Decide whether production artifacts should include source maps based on the project's deployment and source-disclosure requirements.

## Set load paths

Load paths tell Sass where to look for modules in addition to the importing file's directory.

```sh
sass --load-path=node_modules src/styles/app.scss public/css/app.css
```

Use a load path only when the project's dependency layout requires it. Clear module names and explicit project structure are easier to maintain than many overlapping search paths.

## Add repeatable package scripts

When Sass is installed as a project dependency, scripts let every contributor use the same compiler command.

```json
{
  "scripts": {
    "sass:watch": "sass --watch src/styles:public/css",
    "sass:build": "sass --style=compressed src/styles/app.scss public/css/app.css",
    "build": "npm run sass:build"
  },
  "devDependencies": {
    "sass": "^1.0.0"
  }
}
```

The version range is illustrative. For a real project, choose an approved compiler version and commit the package lockfile so builds are reproducible.

Run the scripts with the package manager used by the project:

```sh
npm run sass:watch
npm run build
```

## Keep source and generated CSS organized

Store Sass source separately from generated CSS when that matches the project structure. Avoid editing generated CSS by hand because the next build will overwrite it.

```text
src/styles/     # source SCSS
public/css/     # generated CSS
```

Some projects commit compiled CSS because deployment or consumers require it. Others generate CSS during deployment and ignore it in version control. Choose one policy and document it so the repository does not contain stale output.

## Build reliably in continuous integration

A build pipeline should install dependencies from the lockfile, run the same build script used locally, and fail when Sass compilation fails.

```sh
npm ci
npm run build
```

Compilation catches syntax and module errors. Separate checks may be needed for CSS linting, browser compatibility, visual behavior, and accessibility.

## Know the common command options

- `--watch` recompiles when source files change.
- `--style=expanded` or `--style=compressed` controls CSS formatting.
- `--source-map` generates a source map.
- `--load-path=PATH` adds a module search directory.
- `--quiet-deps` can reduce warnings from dependencies while keeping project warnings visible.

Use `sass --help` in the installed compiler version to inspect its full supported options. Build tools and compiler versions can add or change command behavior, so verify scripts in the project's locked environment.

## Solved exercises

1. **Which file should usually be compiled as the entry point?** The main stylesheet that brings the project's Sass modules together.
2. **Which output style is easier to inspect?** Expanded.
3. **What is the purpose of a source map?** It maps generated CSS back to the Sass source for debugging.
4. **Why commit a package lockfile?** It helps the team install consistent dependency versions.
5. **Should generated CSS be edited directly?** No, edit Sass source and rebuild.

## Solved coding challenge: add a small build workflow

Set up a development watch command and a production CSS command for `src/scss/site.scss`.

```json
{
  "scripts": {
    "styles:dev": "sass --watch --style=expanded src/scss/site.scss public/css/site.css",
    "styles:prod": "sass --style=compressed --no-source-map src/scss/site.scss public/css/site.css",
    "build": "npm run styles:prod"
  }
}
```

Run `npm run styles:dev` while editing. Run `npm run build` to produce compressed CSS without a source map for the production artifact.

## Check your understanding

Use one documented entry point, pin the compiler through the project dependency lock, and keep development and production commands repeatable. Decide deliberately whether compiled CSS and source maps belong in the repository or deployment output.
