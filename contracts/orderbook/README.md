# Orderbook Contract

The orderbook contract stores buy and sell limit orders in FIFO price-level queues on Stellar/Soroban. It assigns each order an identifier, keeps levels sorted by descending price, and lets traders query the best price or cancel their own open orders.

## Public Functions

- `initialize(env, admin)` — Initializes the orderbook once and stores the administrator.
- `place_order(env, trader, side, price, amount)` — Authenticates a trader and adds a new limit order to the appropriate FIFO price level.
- `cancel_order(env, order_id)` — Removes an owner's open order from its price-level queue and marks it as filled.
- `get_order(env, order_id)` — Returns the stored order for the supplied identifier.
- `get_level(env, side, price)` — Returns the order identifiers queued at a price level, oldest first.
- `best_price(env, side)` — Returns the highest buy price or the lowest sell price with open orders.
- `level_count(env, side)` — Returns the number of distinct price levels with open orders.

## Build & Test

Run these commands from the repository root with Rust and Cargo installed:

```bash
rustup target add wasm32v1-none
cargo build --manifest-path contracts/orderbook/Cargo.toml --release --target wasm32v1-none
cargo test --manifest-path contracts/orderbook/Cargo.toml
```
