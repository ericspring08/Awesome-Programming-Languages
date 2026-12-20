# Fid

- **Description** - Fid is a self-hosted systems language with ownership, effects and compiler-checked safety rules. It has no garbage collector: memory is owned and freed by the compiler's ownership rule. Capabilities (`use m with { IO, FS }`), transitive `sandbox { }` blocks, effects inferred across the call graph, compile-time memory budgets and checked annotations (`@crashfree`, `@deterministic`, `@constant_time`, `@secret`/`@tainted`) are verified at compile time. One binary is the compiler, interpreter, test runner, fuzzer, formatter, linter, debugger, profiler and language server, and it builds native Windows and Linux executables with no C toolchain, assembler or linker.
- **Creator** - pledgeandgrow
- **Release Date** - 2026
- **Links** - [Official Website](https://fid-lang.org), [GitHub Repository](https://github.com/pledgeandgrow/fid), [Language Reference](https://github.com/pledgeandgrow/fid/blob/main/docs/reference/reference.md)
- **Applications**
  - Systems programming
  - Native Windows and Linux executables
  - Cross-compilation (x86-64, AArch64, RISC-V, WASM)
  - Security-sensitive tooling (capabilities, sandboxing, taint checking)
  - Embedded and bare metal (Multiboot, UEFI, Cortex-M)

## Package Managers

- ark (built into the compiler: `fid ark`)

## Tutorials

- [Quickstart](https://github.com/pledgeandgrow/fid/blob/main/docs/reference/quickstart.md)
- [Language guide](https://github.com/pledgeandgrow/fid/blob/main/docs/reference/language-guide.md)
