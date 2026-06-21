# StableSwap AMM — Project Brief & Step-by-Step Build Plan

## Project Overview

An Anchor-based Solana program implementing a **two-token StableSwap AMM** (Curve-style) optimized for stablecoin pairs (USDC/USDT, etc.). Uses a hybrid invariant for low slippage near peg, with Pyth oracle-based depeg protection and adaptive fees.

**Program ID:** `CorabfeniSyoc4aLcJe7t9b3RaFX5tzVWXdewU1xuA6B`
**Language:** Rust (Anchor 1.0.0-rc.2)
**Toolchain:** anchor-cli 1.0.0-rc.2, Solana 3.0

## Current Project Location

`/home/sohail/mystuff/10-Work/03-bchain/solana/bootcamp-take02/proj_07_stable_swap`

## Objective

Rebuild the complete project from scratch in a **child folder** (`rebuild/`), step by step, with each step on its own git branch, ending with code identical to the current project. The original (current) project is first git-initialized as a reference.

## Final Expected File Tree

```
rebuild/
├── Anchor.toml
├── Cargo.toml                  # workspace root
├── package.json
├── tsconfig.json
├── jest.config.js
├── .gitignore
├── migrations/
│   └── deploy.ts
├── programs/
│   └── stableswap/
│       ├── Cargo.toml
│       ├── src/
│       │   ├── lib.rs
│       │   ├── constants.rs
│       │   ├── errors.rs
│       │   ├── state.rs
│       │   ├── math.rs
│       │   ├── dynamic_fees.rs
│       │   ├── oracle.rs
│       │   └── instructions/
│       │       ├── mod.rs
│       │       ├── initialize_pool.rs
│       │       ├── modify_liquidity.rs
│       │       ├── swap.rs
│       │       └── check_depeg.rs
│       └── tests/
│           └── litesvm.rs
└── vendor/                      # patched crates (shipped separately)
```

## Step Plan (14 Steps = 14 Branches)

Branch naming convention: `step-NN-description`

| Step | Branch Name | What We Build | Files Created |
|------|-------------|---------------|---------------|
| 1 | `step-01-scaffolding` | Project scaffolding | `Anchor.toml`, `Cargo.toml` (workspace), `programs/stableswap/Cargo.toml`, `package.json`, `.gitignore` |
| 2 | `step-02-constants` | Constants module | `programs/stableswap/src/constants.rs` |
| 3 | `step-03-errors` | Error codes | `programs/stableswap/src/errors.rs` |
| 4 | `step-04-state` | Pool state + OracleConfig | `programs/stableswap/src/state.rs` |
| 5 | `step-05-math` | StableSwap invariant math | `programs/stableswap/src/math.rs` |
| 6 | `step-06-dynamic-fees` | Adaptive fee logic | `programs/stableswap/src/dynamic_fees.rs` |
| 7 | `step-07-oracle` | Pyth oracle parsing | `programs/stableswap/src/oracle.rs` |
| 8 | `step-08-init-pool` | Initialize pool instruction | `programs/stableswap/src/instructions/mod.rs`, `instructions/initialize_pool.rs` |
| 9 | `step-09-liquidity` | Add/remove liquidity | `instructions/modify_liquidity.rs` |
| 10 | `step-10-swap` | Swap instruction | `instructions/swap.rs` |
| 11 | `step-11-check-depeg` | Check depeg instruction | `instructions/check_depeg.rs` |
| 12 | `step-12-lib-rs` | Wire lib.rs entrypoint | `programs/stableswap/src/lib.rs` |
| 13 | `step-13-tests` | LiteSVM integration tests | `programs/stableswap/tests/litesvm.rs` |
| 14 | `step-14-migration` | Deploy script | `migrations/deploy.ts`, `tsconfig.json`, `jest.config.js` |

## Dependencies & Key Constraints

**Crates:**
- `anchor-lang = "1.0.0-rc.2"` (feature: `init-if-needed`)
- `anchor-spl = "1.0.0-rc.2"` (features: `token`, `associated_token`)
- `bytemuck = "1"` (feature: `derive`)
- `base64ct = ">=1.0.0, <1.8.0"` (pinned to avoid edition2024)
- Dev: `anchor-litesvm = "0.3.0"`, `solana-sdk = "~3.0"`

**Vendor patches** (in workspace `Cargo.toml`):
- `solana-shred-version = { path = "vendor/solana-shred-version-3.0.1" }`
- `solana-cluster-type = { path = "vendor/solana-cluster-type-3.1.0" }`
- `solana-epoch-rewards = { path = "vendor/solana-epoch-rewards-3.0.1" }`
- `solana-slot-hashes = { path = "vendor/solana-slot-hashes-3.0.1" }`

**Cargo profile:** `overflow-checks = true`, `lto = "fat"`, `codegen-units = 1`

## Architecture & Design Notes

### Module Dependency Graph (what imports what)
```
lib.rs
 ├── constants.rs    (no deps)
 ├── errors.rs       (no deps)
 ├── state.rs        → constants
 ├── dynamic_fees.rs → constants, errors
 ├── oracle.rs       → constants, errors (bytemuck)
 ├── math.rs         → constants, dynamic_fees, errors
 └── instructions/
      ├── mod.rs              (re-exports)
      ├── initialize_pool.rs  → constants, errors, oracle, state
      ├── modify_liquidity.rs → constants, errors, math, oracle, state
      ├── swap.rs             → constants, errors, math, oracle, state
      └── check_depeg.rs      → constants, errors, oracle, state
```

### Key Math (StableSwap Invariant)

For 2 tokens:
```
4·A·(x + y) + D = 4·A·D + D³/(4·x·y)
```
- `D` = invariant (computed via Newton-Raphson)
- `y` = output reserve given new input reserve (Newton-Raphson)
- `A` = amplification coefficient (1–1,000,000)

### Account Architecture
- **Pool PDA** = `[b"pool", lp_mint]` — stores admin, amp, fees, token_mints, oracle_config, pause flag
- **Vaults** = canonical ATAs of pool PDA for each token
- **LP Mint** = SPL token mint with pool PDA as mint authority
- **Swap** uses remaining accounts (not named in struct) for vaults + user ATAs

### Oracle Integration
- Validates Pyth price accounts via magic/version/type header check
- Normalizes all prices to 1e9 fixed-point
- Checks freshness against `max_price_age_sec`
- Detects depeg via `price - 1$` deviation in bps
- Adaptive fees ramp from `base_fee_bps` to `max_dynamic_fee_bps` based on imbalance

## Test Command
```bash
cargo test -p stableswap --test litesvm
```
Located in `Anchor.toml` as the `[scripts] test` entry.

## Build Command
```bash
anchor build
```

## Methodology
1. Each step creates a new branch from `main`
2. Each branch adds incrementally to the codebase
3. After all steps, `main` should have the complete code (identical to current project)
4. The original project remains untouched as reference

## Reference (Original Project)
The original project lives at the root of this repo. The `rebuild/` folder will be the new step-by-step build.
