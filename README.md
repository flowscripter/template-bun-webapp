# template-bun-webapp

[![version](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/version.svg)](https://github.com/flowscripter/template-bun-webapp/releases)
[![build](https://github.com/flowscripter/template-bun-webapp/actions/workflows/release-bun-webapp.yml/badge.svg?branch=main)](https://github.com/flowscripter/template-bun-webapp/actions/workflows/release-bun-webapp.yml?query=branch%3Amain+is%3Asuccess)
[![coverage](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/coverage.svg)](https://github.com/flowscripter/template-bun-webapp/blob/badges/coverage.md)
[![docs](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/docs.svg)](https://flowscripter.github.io/template-bun-webapp/index.html)
[![license](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/license.svg)](https://github.com/flowscripter/template-bun-webapp/blob/main/LICENSE)

> Project template for a webapp with Bun and Rust compiled to WASM library dependencies

## Hosted Webapp Demo

Go to: https://flowscripter.github.io/template-bun-webapp/

## Development

Requires Bun 1.4.6 or newer (`bun fmt` and `bun lint` are built in).

Install dependencies:

`bun install`

Test:

`bun test`

Serve dev version:

`bun html/index.html`

and verify the browser console displays:

```
Hello
World
Hello
World 6
```

Bundle:

`bun run build`

Format:

`bun fmt`

Format check:

`bun fmt --check`

Lint (warnings fail the check):

`bun lint --max-warnings=0 src/ tests/`

Formatting and linting use Bun's built-in `bun fmt` and `bun lint` with their default style and rules. Lint warnings fail the check, as they do in CI.

## Functional Tests

Refer to [functional_tests/README.md](functional_tests/README.md)

## Documentation

### Overview

Sample mermaid diagram to test rendering in markdown:

```mermaid
classDiagram
    Foo <|-- Bar
```

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter
