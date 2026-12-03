# Getting started

This guide gets the repository running locally. The packages are not published yet, so khaos is currently used from its source workspace.

## Requirements

Install the following tools:

- Node.js 22.12 or newer
- pnpm 9 or newer
- A stable Rust toolchain
- A C/C++ build toolchain supported by Rust and NAPI-rs

Check the installed versions:

```bash
node --version
pnpm --version
rustc --version
cargo --version
```

## Clone the repository

```bash
git clone https://github.com/theobiabo/khaos.git
cd khaos
pnpm install
```

`pnpm install` installs Turborepo, NAPI-rs tooling, and TypeScript dependencies. Cargo downloads Rust dependencies when a Rust command first runs.

## Build the workspace

```bash
pnpm build
```

The root build performs these steps:

1. Build the Rust workspace with Cargo.
2. Build the native Node.js module with NAPI-rs.
3. Compile the TypeScript package.

## Run all tests

```bash
pnpm test
```

This validates the Rust pipeline, native binding, and TypeScript wrapper.

## Run linting and type checks

```bash
pnpm lint
pnpm typecheck
```

The lint command runs Rust formatting checks, Clippy with warnings denied and TypeScript checks.

## Format Rust code

```bash
pnpm format
```

## Run the documentation site

```bash
pnpm docs:dev
```

Install mdBook with `cargo install mdbook --locked`, then open the local URL printed by the server. Build the static book with `pnpm docs:build`.

## Run the Rust TUI

Pass a recorded sample file to the CLI:

```bash
cargo run -p khaos_cli -- path/to/sample.bin
```

Press `g` to generate 32 bytes and `q` or `Esc` to quit. See [Rust TUI](cli.md) for its current behavior and planned source adapters.

## Work on only the Rust core

```bash
cargo test -p khaos_core
cargo clippy -p khaos_core --all-targets -- -D warnings
```

Use this faster loop when changing extraction or pool behavior.

## Work on only the native binding

```bash
pnpm --filter @khaos/native build
```

This generates the local native module and its TypeScript declarations in `crates/khaos_napi`.

## Work on only the TypeScript package

Run the wrapper tests and build the native dependency through Turbo:

```bash
pnpm exec turbo run test --filter=@khaos/typescript
```

Run `pnpm dev` to build the native binding and start the TypeScript watcher.

## Next steps

Continue with [TypeScript usage](node_bindings.md) for the primary integration path, or [Rust usage](rust_usage.md) when you need the core crate directly.
