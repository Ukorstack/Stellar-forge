# Bonding Curve Contract

The Bonding Curve contract implements a continuous token model on Stellar's Soroban platform. It maintains a reserve of one token (the reserve token) that backs a second token (the continuous token), with a configurable reserve ratio that determines how the price adjusts as supply grows or shrinks. A basis-point fee is applied to every buy and sell to cover protocol costs.

## Public Functions

| Function | Description |
|----------|-------------|
| `initialize(token, reserve_token, reserve_ratio, fee_percentage)` | Sets up the contract with the continuous token address, the reserve token address, the reserve ratio (expressed as a fraction of 10 000, e.g. `5000` for 50 %), and the fee in basis points. Can only be called once. |
| `buy(buyer, amount, max_cost)` | Mints `amount` of the continuous token for `buyer`. Calculates the reserve cost via the bonding curve, adds the fee, then transfers the total cost from the buyer to the contract and mints the tokens. Reverts if the total cost exceeds `max_cost` (slippage guard). |
| `sell(seller, amount, min_return)` | Burns `amount` of the continuous token from `seller`. Calculates the reserve return via the bonding curve, deducts the fee, then transfers the net return from the contract to the seller. Reverts if the net return falls below `min_return` (slippage guard). |

## Curve Modes

The reserve ratio controls the pricing curve used internally:

- **100 % (`10000`)** — constant price; cost scales linearly with supply.
- **50 % (`5000`)** — linear bonding curve; price increases linearly with supply.
- **Other values** — linear fallback approximation.

## Build

> Requires the [Soroban CLI](https://soroban.stellar.org/docs/getting-started/setup) and the `wasm32-unknown-unknown` Rust target.

```bash
# From the repo root
cargo build --manifest-path contracts/bonding-curve/Cargo.toml \
  --target wasm32-unknown-unknown \
  --release
```

The compiled WASM artifact is written to:

```
target/wasm32-unknown-unknown/release/bonding_curve.wasm
```

## Test

```bash
# From the repo root
cargo test --manifest-path contracts/bonding-curve/Cargo.toml \
  --features testutils
```
