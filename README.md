# Sui Atomic Swap Smart Contract

A Move smart contract on the Sui blockchain that enables trustless, atomic two-party asset exchanges using an escrow-based pattern. Two participants can safely swap arbitrary on-chain objects without relying on a trusted third party.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Modules](#modules)
  - [escrow::lock](#escrowlock)
  - [escrow::shared](#escrowshared)
- [Swap Flow](#swap-flow)
- [Structs](#structs)
- [Functions](#functions)
- [Events](#events)
- [Error Codes](#error-codes)
- [Prerequisites](#prerequisites)
- [Build](#build)
- [Test](#test)
- [Deploy](#deploy)
- [Project Structure](#project-structure)
- [License](#license)

## Overview

This contract implements a two-party atomic swap mechanism on Sui. It combines a **lock/key** pattern with a **shared escrow** object to coordinate the exchange of two arbitrary objects between two parties in a single transaction. The design guarantees that either both legs of the swap settle, or neither does — making it fully atomic.

Unlike classical Hash Time-Locked Contracts (HTLCs) that use hash preimages, this implementation uses Sui object IDs as the coordination reference. The `Key` object ID serves as the `exchange_key` that binds the two sides of the swap together.

## Architecture

The swap relies on two cooperating modules:

1. **Lock Module** — Wraps an object inside a `Locked<T>` container and produces a `Key`. The object can only be retrieved by presenting the matching `Key`.

2. **Shared (Escrow) Module** — Creates a shared `Escrow<T>` object that holds one party's asset. The escrow records the intended `recipient` and the `exchange_key` (the ID of the `Key` that the recipient must present). The recipient completes the swap by calling `swap` with the matching `Key` and their own `Locked<U>` object.

Both modules use **dynamic object fields** to store the wrapped assets, preserving their original types and ownership rules.

## Modules

### escrow::lock

Handles wrapping and unwrapping objects with key-based access control.

**Structs:**

| Struct | Description |
|--------|-------------|
| `Locked<T>` | A container holding an object of type `T`, accessible only with the correct `Key`. Has `key + store` abilities. |
| `Key` | A unique key object used to unlock a `Locked<T>`. Has `key + store` abilities. |
| `LockedObjectKey` | Internal key type for the dynamic object field storing the wrapped object. |

**Functions:**

| Function | Signature | Description |
|----------|-----------|-------------|
| `lock` | `public fun lock<T: key + store>(obj: T, ctx: &mut TxContext): (Locked<T>, Key)` | Wraps `obj` into a `Locked<T>` and returns it along with a `Key`. Emits `LockCreated`. |
| `unlock` | `public fun unlock<T: key + store>(mut locked: Locked<T>, key: Key): T` | Verifies the `Key` matches, unwraps and returns the stored object. Destroys both the `Locked<T>` and `Key`. Emits `LockDestroyed`. |

**Events:**

| Event | Fields | Description |
|-------|--------|-------------|
| `LockCreated` | `lock_id`, `key_id`, `creator`, `item_id` | Emitted when an object is locked. |
| `LockDestroyed` | `lock_id` | Emitted when a locked object is unlocked. |

**Error Codes:**

| Code | Name | Description |
|------|------|-------------|
| `0` | `ELockKeyMistmach` | The provided `Key` does not match the `Locked<T>` object. |

---

### escrow::shared

Handles the escrow creation, swap execution, and cancellation logic.

**Structs:**

| Struct | Description |
|--------|-------------|
| `Escrow<T>` | A shared object holding one party's escrowed asset. Records the `sender`, `recipient`, and `exchange_key`. Has `key + store` abilities. |
| `EscrowedObjectKey` | Internal key type for the dynamic object field storing the escrowed object. |

**Functions:**

| Function | Signature | Description |
|----------|-----------|-------------|
| `create` | `public fun create<T: key + store>(escrowed: T, exchange_key: ID, recipient: address, ctx: &mut TxContext)` | Creates a shared `Escrow<T>` holding the caller's asset. The `exchange_key` should be the object ID of the `Key` that the counterparty will use to complete the swap. Emits `EscrowCreated`. |
| `swap` | `public fun swap<T: key + store, U: key + store>(mut escrow: Escrow<T>, key: Key, locked: Locked<U>, ctx: &TxContext): T` | Called by the `recipient` to complete the swap. Verifies the caller is the designated recipient and that the `Key` matches the `exchange_key`. Unlocks and sends the `Locked<U>` counter-asset to the escrow sender, returns the escrowed `T` to the caller. Emits `EscrowSwapped`. |
| `return_to_sender` | `public fun return_to_sender<T: key + store>(mut escrow: Escrow<T>, ctx: &TxContext): T` | Cancels the escrow and returns the escrowed asset to the original sender. Emits `EscrowedCancelled`. |

**Events:**

| Event | Fields | Description |
|-------|--------|-------------|
| `EscrowCreated` | `escrow_id`, `key_id`, `sender`, `recipient`, `item_id` | Emitted when an escrow is created. |
| `EscrowSwapped` | `escrow_id` | Emitted when a swap is successfully completed. |
| `EscrowedCancelled` | `escrow_id` | Emitted when an escrow is cancelled. |

**Error Codes:**

| Code | Name | Description |
|------|------|-------------|
| `0` | `EMismatchedSenderRecipient` | The caller is not the designated `recipient` of the escrow. |
| `1` | `EMismatchedExchangeObject` | The provided `Key` does not match the `exchange_key` stored in the escrow. |

## Swap Flow

A complete atomic swap between **Alice** and **Bob** proceeds as follows:

### Step 1: Off-Chain Agreement

Alice and Bob agree off-chain on which objects they want to exchange.

### Step 2: Bob Locks His Object

Bob calls `lock::lock` with his object, receiving a `Locked<U>` and a `Key`. Bob shares the `Key` object ID with Alice off-chain.

```
let (locked_obj, key) = lock::lock(bobs_object, ctx);
// Bob shares object::id(&key) with Alice
```

### Step 3: Alice Creates the Escrow

Alice calls `shared::create`, depositing her object into a shared escrow. She specifies:
- `exchange_key`: the `Key` ID that Bob shared with her
- `recipient`: Bob's address

```
shared::create(alices_object, key_id, bobs_address, ctx);
```

### Step 4: Bob Completes the Swap

Bob calls `shared::swap` with the shared `Escrow`, his `Key`, and `Locked<U>`. The contract:
1. Verifies Bob is the designated `recipient`
2. Verifies the `Key` matches the `exchange_key`
3. Unlocks Bob's `Locked<U>` and transfers it to Alice
4. Returns Alice's escrowed object to Bob

```
let alices_object = shared::swap(escrow, key, locked_obj, ctx);
```

### Result

- Alice receives Bob's object
- Bob receives Alice's object
- The swap is atomic — both transfers happen in a single transaction

### Alternative: Cancellation

If Bob never completes the swap, Alice can cancel by calling `return_to_sender` to reclaim her escrowed object.

## Prerequisites

- [Sui CLI](https://docs.sui.io/guides/developer/getting-started/sui-install) installed and configured
- A Sui wallet with sufficient gas for deployment

Verify your installation:

```bash
sui --version
```

## Build

Compile the Move package:

```bash
sui move build
```

## Test

Run the test suite:

```bash
sui move test
```

The lock module includes tests for:
- Successful lock and unlock flow
- Key mismatch failure (expected abort)

## Deploy

Publish the package to the Sui network:

```bash
sui client publish --gas-budget <BUDGET>
```

Replace `<BUDGET>` with the desired gas budget (e.g., `100000000`).

The package address `0x0` in `Move.toml` is a placeholder that gets replaced with the actual published address at deploy time.

## Project Structure

```
sui-atomic-swap-smart-contract/
├── Move.toml              # Package manifest (name: escrow, edition: 2024.beta)
├── .gitignore             # Ignores build artifacts
├── sources/
│   ├── lock.move          # Lock/Key module with unit tests
│   └── shared.move        # Shared escrow module for atomic swaps
└── tests/
    └── escrow_tests.move  # Integration test scaffold (placeholder)
```

## License

This project does not currently specify a license. Please add a license to `Move.toml` before using in production.
