# template-bun-webapp

[![version](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/version.svg)](https://github.com/flowscripter/template-bun-webapp/releases)
[![build](https://github.com/flowscripter/template-bun-webapp/actions/workflows/release-bun-webapp.yml/badge.svg?branch=main)](https://github.com/flowscripter/template-bun-webapp/actions/workflows/release-bun-webapp.yml)
[![coverage](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/coverage.svg)](https://github.com/flowscripter/template-bun-webapp/actions/workflows/release-bun-webapp.yml?query=branch%3Amain)
[![docs](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/docs.svg)](https://flowscripter.github.io/template-bun-webapp/index.html)
[![license](https://raw.githubusercontent.com/flowscripter/template-bun-webapp/badges/license.svg)](https://github.com/flowscripter/template-bun-webapp/blob/main/LICENSE)

> Project template for a webapp with Bun and Rust compiled to WASM library
> dependencies.

## Hosted Webapp Demo

Go to: https://flowscripter.github.io/template-bun-webapp/

## Development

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

`bunx oxfmt`

Lint:

`bunx oxlint src/ tests/`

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
