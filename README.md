# zero2prod
Zero to production in rust book

## Development setup

Install [rustup](https://rustup.rs/), then run these commands from the repository root.

```sh
cargo setup
cargo build
```

Rustup installs the stable toolchain and missing components listed in [rust-toolchain.toml](rust-toolchain.toml).
The [`cargo setup` alias](.cargo/config.toml) installs developer tooling.

## Cargo commands

- `cargo run` - run the application
- `cargo test` - run the tests
- `cargo fmt -- --check` - ensure the code is formatted
- `cargo watch -x test` - rerun tests when files change
- `cargo deny check` - check dependencies against the rules in `deny.toml`
- `cargo llvm-cov` - generate code coverage
- `cargo clippy` - run clippy lints 
- `cargo build` - build an executable binary of the application.

## Releases

Push a new tag starting with `v` on the commit you want to release.
For example, to release the current commit as `v0.1.0`, run

```sh
git tag -a v0.1.0 -m "Release v0.1.0"
git push origin v0.1.0
```

After the checks pass, GitHub Actions publishes a GitHub Release with generated
notes and `zero2prod-linux-x86_64.tar.gz`. Ordinary branch pushes and pull
requests run the checks without publishing a release.
