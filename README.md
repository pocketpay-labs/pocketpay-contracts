# PocketPay Contracts

[![CI](https://github.com/pocketpay-labs/pocketpay-contracts/actions/workflows/ci.yml/badge.svg)](https://github.com/pocketpay-labs/pocketpay-contracts/actions/workflows/ci.yml)
![Soroban SDK](https://img.shields.io/badge/soroban--sdk-22.0.0-blue)
![Rust](https://img.shields.io/badge/rust-2021-orange)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

Soroban smart contracts for the **PocketPay** ecosystem on Stellar. This repository houses the `SavingsVault` contract (`contracts/savings_vault`), enabling non-custodial token deposits, withdrawals, time-locked savings entries, and time-bounded emergency pause controls backed by Stellar Asset Contracts (SAC).

> **Note:** Currently targeted at Stellar Testnet. Complete an independent third-party security audit before mainnet deployment.

---

## Ecosystem

| Repository | Purpose |
|---|---|
| **[pocketpay-contracts](https://github.com/pocketpay-labs/pocketpay-contracts)** | Soroban smart contracts (`SavingsVault`) |
| **[pocketpay-sdk](https://github.com/pocketpay-labs/pocketpay-sdk)** | TypeScript SDK for Stellar payments, accounts, and Soroban vault calls |
| **[pocketpay-mobile](https://github.com/pocketpay-labs/pocketpay-mobile)** | React Native / Expo mobile wallet consuming the SDK and contracts |

---

## Key Features

- **SAC-Backed Custody**: Real token transfers via Soroban's `token::Client` (`deposit`, `withdraw`, `withdraw_lock`) with Checks-Effects-Interactions (CEI) state ordering.
- **Multi-Lock Savings**: Users can create multiple independent time-locked entries (`LockEntry`) per account, extend lock maturity (`extend_lock`), and withdraw matured locks individually (`withdraw_lock`).
- **Non-Custodial Admin Boundaries**: The admin cannot withdraw, sweep, or redirect user funds. Emergency `pause()` is capped at 30 days (`MAX_PAUSE_DURATION_SECS`) and only blocks new deposits, new locks, and lock extensions—user withdrawals (`withdraw`, `withdraw_lock`) always remain open.
- **Configurable Policy Rules**: Admin-configurable minimum deposit floor (`MinDepositAmount`) and lock duration bounds (`MinLockDurationSecs` ≤ `MaxLockDurationSecs`).
- **State Archival Resilience**: Instance and persistent storage TTLs are extended on state-changing operations; locked balance totals use O(1) `TotalLocked(Address)` tracking.
- **Deterministic Error Codes**: Structured `#[contracterror]` `u32` codes (`1000`–`8099`) for reliable SDK and mobile client error mapping.

---

## Contract API Reference (`SavingsVault`)

### Lifecycle & Configuration

| Function | Description | Auth |
|---|---|---|
| `initialize(admin, token)` | One-time setup recording admin and accepted SAC token address | `admin` |
| `get_version()` | Returns the contract semantic version (`"0.1.0"`) | Read-only |
| `get_token()` | Returns the configured SAC token address | Read-only |
| `get_admin()` | Returns the current admin address | Read-only |
| `transfer_admin(admin, new_admin)` | Transfers admin privileges to `new_admin` | `admin` |
| `get_config()` | Returns `ContractConfig` (token, admin, version, pause state, rules) | Read-only |

### Emergency Pause & Policy Rules

| Function | Description | Auth |
|---|---|---|
| `pause(admin, duration_secs)` | Activates emergency pause (`1` to `2,592,000` seconds) | `admin` |
| `unpause(admin)` | Clears an active pause immediately | `admin` |
| `is_paused()` | Returns `true` if paused and not yet expired | Read-only |
| `set_min_deposit_amount(admin, min_amount)` | Sets minimum deposit floor (`0` disables) | `admin` |
| `get_min_deposit_amount()` | Returns current minimum deposit floor | Read-only |
| `set_max_lock_duration(admin, max_duration_secs)` | Sets maximum lock duration in seconds (`0` disables) | `admin` |
| `get_max_lock_duration()` | Returns current maximum lock duration | Read-only |
| `set_min_lock_duration(admin, min_duration_secs)` | Sets minimum lock duration in seconds (`0` disables) | `admin` |
| `get_min_lock_duration()` | Returns current minimum lock duration | Read-only |

### Core Vault & Lock Operations

| Function | Description | Auth |
|---|---|---|
| `deposit(user, amount)` | Transfers `amount` tokens into vault and credits available balance | `user` |
| `withdraw(user, amount)` | Withdraws `amount` from available (unlocked) balance | `user` |
| `lock_funds(user, amount, unlock_time)` | Moves `amount` from available balance into a new lock; returns `lock_id` | `user` |
| `withdraw_lock(user, lock_id)` | Withdraws a matured, non-withdrawn lock entry | `user` |
| `extend_lock(user, lock_id, new_unlock_time)` | Extends an active lock's maturity timestamp | `user` |

### Read Models & Pagination

| Function | Description |
|---|---|
| `get_balance(user)` | Returns available (unlocked) balance |
| `get_locked_balance(user)` | Returns sum of all non-withdrawn lock amounts |
| `get_balance_snapshot(user)` | Returns `BalanceSnapshot` (`unlocked`, `locked`, `total`, `withdrawable`) |
| `get_lock_summary(user)` | Returns `LockSummary` (counts, totals, earliest/latest unlock times) |
| `can_withdraw(user)` | Returns `true` if the user has at least one matured lock |
| `get_lock(user, lock_id)` | Returns `Option<LockEntry>` for a specific lock ID |
| `list_locks(user, offset, limit)` | Paginated list of user locks (`MAX_LOCK_PAGE_SIZE = 50`) |
| `list_matured_locks(user, offset, limit)` | Paginated list of matured, non-withdrawn locks |
| `get_matured_lock_count(user)` | Count of matured, non-withdrawn locks |
| `get_matured_balance(user)` | Total withdrawable amount across matured locks |

---

## Contract Error Codes

| Range | Category | Examples |
|---|---|---|
| `1000–1099` | Validation | `AmountNotPositive (1001)`, `UnlockTimeNotInFuture (1002)`, `AmountBelowMinimumDeposit (1005)`, `PauseDurationExceedsMaximum (1008)` |
| `2000–2099` | Authorization | `NotAuthorizedAdmin (2001)` |
| `3000–3099` | Lifecycle | `AlreadyInitialized (3001)`, `NotInitialized (3002)`, `ContractPaused (3003)` |
| `4000–4099` | Accounting | `InsufficientBalance (4001)`, `InsufficientBalanceToLock (4002)`, `ArithmeticOverflow (4003)` |
| `5000–5099` | Locks | `LockNotFound (5001)`, `LockAlreadyWithdrawn (5002)`, `LockNotMatured (5003)`, `ExtendLockTimeNotIncreased (5004)` |
| `6000–6099` | Storage | `StorageVersionUnsupported (6001)`, `RequiredStorageEntryMissing (6002)` |
| `7000–7099` | Token / SAC | `TokenNotConfigured (7001)` |
| `8000–8099` | Admin Rotation | `CannotTransferAdminToSelf (8001)`, `CannotTransferAdminToContractAddress (8002)` |

---

## Project Structure

```text
pocketpay-contracts/
├── Cargo.toml                         # Workspace configuration (release opt-level = "z", overflow-checks = true)
├── Makefile                           # build-release, wasm-size, verify targets
├── contracts/savings_vault/
│   ├── src/
│   │   ├── lib.rs                     # SavingsVault contract implementation
│   │   └── test/                      # Unit, invariant, and proptest fuzz suites
│   └── test_snapshots/                # Soroban ledger test snapshots
├── scripts/
│   ├── deploy-testnet.sh              # Build release WASM and deploy via stellar CLI
│   └── report-wasm-size.sh            # WASM binary size check
├── docs/                              # Architecture, threat models, invariants, checklists
└── .github/workflows/ci.yml           # CI: fmt, clippy, test, wasm32 release build
```

---

## Getting Started

### Prerequisites

- **Rust** (stable) with the `wasm32-unknown-unknown` target:
  ```bash
  rustup target add wasm32-unknown-unknown
  ```
- **Stellar CLI** (`stellar`) for Testnet deployment and contract invocation.

### Build & Verify Locally

```bash
# Check formatting
cargo fmt --check

# Run Clippy (library crate, warnings as errors)
cargo clippy --lib -- -D warnings

# Run all unit, invariant, and property tests
cargo test --workspace

# Build optimized release WASM
cargo build --release --target wasm32-unknown-unknown
```

Or use the `Makefile`:

```bash
make build-release
make wasm-size
```

### Deploy to Stellar Testnet

1. Build and deploy the contract WASM using a funded Stellar CLI source account:
   ```bash
   ./scripts/deploy-testnet.sh <source-account>
   ```
2. Initialize the deployed contract immediately with your admin address and SAC token contract ID:
   ```bash
   stellar contract invoke \
     --id <CONTRACT_ID> \
     --source <source-account> \
     --network testnet \
     -- initialize \
     --admin <ADMIN_ADDRESS> \
     --token <SAC_TOKEN_CONTRACT_ID>
   ```

- **Testnet RPC**: `https://soroban-testnet.stellar.org:443`
- **Network Passphrase**: `Test SDF Network ; September 2015`
- **Explorer**: [stellar.expert/explorer/testnet](https://stellar.expert/explorer/testnet)

---

## Security Considerations

- **Pre-audit status**: This contract has not undergone an external third-party audit; review all security assumptions before mainnet deployment.
- **Authorization & Isolation**: All user mutations require `user.require_auth()`; all admin mutations require `admin.require_auth()` and match `DataKey::Admin`.
- **Threat Models & Specs**:
  - [Admin Role](docs/admin-role.md)
  - [Admin & Emergency Mechanism Threat Model](docs/admin-pause-threat-model.md)
  - [State Machine](docs/state-machine.md)

---

## Contributing & License

- See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening a pull request.
- Release history is tracked in [CHANGELOG.md](CHANGELOG.md).
- Licensed under the [MIT License](LICENSE).
