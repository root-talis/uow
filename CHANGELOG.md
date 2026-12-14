# Changelog

## v0.0.3

Implemented `fmt::Debug` for `TxManager` to support tracing `#[instrument]`.

Moved explicit `sqlx::query("ROLLBACK")` from `SqliteTxManager::transaction` into `UoW::rollback`.

## v0.0.2

Minor release:
  - fixed autotests and crates.io publication issues
  - updated dependencies

## v0.0.1

Initial release:
  - `uow` crate
  - `UoW`, `TxManager`, `IsolationLevelSelector` traits
  - `sqlx/postgresql` implementation
  - `sqlx/sqlite` implementation
  - `examples/balance-transfer` with in-memory sqlite database
  - a `README.md` with explanation of what this is
