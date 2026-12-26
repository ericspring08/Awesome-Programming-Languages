# Brakvo

## Overview

Brakvo is a secure programming language with Spanish and English keywords, created in Juncos, Puerto Rico, by Israel Requena Arzuaga. Programs can be written in Spanish (`funcion`, `sea`, `si`, `segun`, `estructura`, `retorna`) with a `// brakvo:es` header, or in English (`fn`, `let`, `if`, `match`, `struct`, `return`). Brakvo is free to use under a proprietary license.

## Key Features

- **Spanish and English keywords:** write the same language in Spanish or English.
- **Secure by design:** sandbox by default — no shell, network, environment variables, files, or `eval`; capabilities such as files, network, database, and UI are off by default and enabled only with explicit, confined flags.
- **Gradual typing:** optional type annotations and typed structures, checked when types are known.
- **Functions and control flow:** recursion, closures, `si`/`sino`, `segun`, loops, lists, maps, string interpolation, and `intenta`/`captura` error handling.
- **Native and WebAssembly compilation:** compile to native executables or WASM, in addition to running with the interpreter and the web playground.

## Paradigm

Multi-paradigm, with an imperative and functional style (functions, recursion, and closures) and typed structures.

## Typing

Gradual typing: annotations are optional, and the checker catches incompatible assignments, operations, arguments, and returns when types are known.

## Use Cases

- Learning to program in Spanish or English
- Secure scripting and small applications
- Web playground experiments, games, and local UI pages
- Native command-line programs and WebAssembly targets

## Installation

Try Brakvo for free in the web playground, or download the official binaries from the releases page:

- Playground: https://brakvo.pages.dev/
- Downloads: https://github.com/shaseypr/Brakvo/releases

## Code Example

```brakvo
// brakvo:es
funcion fib(n: entero) -> entero {
    si n < 2 {
        retorna n
    }
    retorna fib(n - 1) + fib(n - 2)
}

imprimir("Hola desde Juncos, Puerto Rico")
imprimir(fib(10))
```

## Community & Ecosystem

- Website: https://brakvo.pages.dev/landing.html?utm_source=github-awesome
- Repository: https://github.com/shaseypr/Brakvo
- Community page: https://brakvo.pages.dev/comunidad.html
- Learn Brakvo for free: https://brakvo.pages.dev/aprende.html

## Learning Resources

- [Official website](https://brakvo.pages.dev/landing.html?utm_source=github-awesome)
- [Playground](https://brakvo.pages.dev/)
- [Learn Brakvo](https://brakvo.pages.dev/aprende.html)
- [GitHub repository](https://github.com/shaseypr/Brakvo)
