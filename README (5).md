# CBDC Prototype: Anonymous Token-Based Digital Currency

> **Status: under development.** The design phases are complete. This repository currently contains the full design checklist (`CHECKLIST.md`); schema and implementation code will be added as each phase is finished. See [Project Status](#project-status).

A proof-of-concept Central Bank Digital Currency (CBDC) that models the anonymity of physical cash. Value is held as discrete **tokens** owned by public keys, with no user accounts, no KYC data, and no balances tied to an identity. The prototype is built in Python and SQLite.

The design is informed by the World Bank Group's technical note on CBDCs.

## Why token-based?

This project started as an account-based model and was redesigned after it was found to conflict with a core requirement: **no bank or central bank should be able to see what a person holds**, just as with physical cash. Account-based systems tie balances to identities, so the model was replaced with a token-based one.

## Core Requirements

- Proof-of-concept scope
- Digital signatures using public/private key pairs
- Token handoff that replicates the transfer of physical cash
- Full anonymity, modeled on cash
- Interest on deposits

## Design Overview

### Tokens
- Each token has a `token_id` (UUID), `denomination`, `holder_public_key`, `status`, and `created_at`.
- Fixed denominations: **1, 5, 10, 50, 100**, to stay close to real cash.
- Spent tokens are **never deleted**. They are kept with `status = 'spent'` for auditability, and only `active` tokens can be spent. This also provides the double-spend check.

### Transfers (UTXO-style spend-and-mint)
1. Check that the sender's total balance covers the amount (reject amounts ≤ 0 immediately).
2. Select input tokens with a **greedy** algorithm, largest first.
3. Mark the inputs as spent.
4. Mint new tokens to the receiver (the exact amount) and **change tokens back to the sender**, both broken into denominations greedily.
5. Log the transfer.

A transfer can use multiple input and output tokens. Self-transfers are allowed and double as **token consolidation**, with no special-case code.

### Signatures
Each transfer is signed over `{input_token_ids, receiver_public_key, output_amount, timestamp}`. Each field closes a specific tampering vector:

| Field | Prevents |
|---|---|
| `input_token_ids` | Substituting different tokens after signing |
| `receiver_public_key` | Redirecting funds to another recipient |
| `output_amount` | Changing the split between receiver and change |
| `timestamp` | Replaying an old valid signature |

### Privacy: fresh keys
Every withdrawal, incoming transfer, and change output uses a **fresh, disposable public key**, so there is no persistent identity key that accumulates linkable history (address-reuse avoidance). A person's total holdings are tracked at the wallet/client level and never in the central system. The system has no `users` table at all.

### Banks
Commercial banks act only as **distribution and redemption points**.
- **Withdrawal:** bank vault → user's fresh public key (a normal transfer signed by the bank).
- **Redemption:** user's tokens → bank's public key.
- A bank's vault is simply all active tokens held by the bank's public key.
- Transfers carry a `type` (`transfer` / `withdrawal` / `redemption`) for audit clarity.

### Deposits (the one deliberate anonymity exception)
Interest requires linking value over time, so a deposit is tied to **one persistent public key** for its lifetime. This is a documented trade-off, similar to the difference between holding cash and keeping money in a savings account.
- Deposited tokens are marked spent and a `deposits` record is created (public key, amount, rate, start date, maturity date, withdrawn status).
- **Simple interest:** `interest = principal × rate × (time_held / time_period)`
- Early withdrawal is allowed, with interest prorated to the actual time held.
- On withdrawal, fresh tokens (principal + interest) are minted to a **new disposable key**, which restores cash-like anonymity.

## Project Status

| Phase | Status |
|---|---|
| Design decisions, token model, bank mechanics, deposit mechanics | Complete |
| Schema design (DBML/ERD) | In progress |
| Core database and central bank layer | Next |
| Bank distribution/redemption layer | Planned |
| Transfer engine (signatures, double-spend check, change-making) | Planned |
| Deposits and interest layer | Planned |
| CLI demo | Planned |

The full phase-by-phase breakdown, with all design decisions and their reasoning, is in [`CHECKLIST.md`](./CHECKLIST.md).

## Tech Stack

- Python
- SQLite

## Known Limitations (by design, for a proof of concept)

- Single database, so there is no real distributed ledger. Double-spend protection does not extend across concurrent or distributed nodes. A DB-level lock or transaction isolation is planned for the transfer engine.
- No cryptographic hardening beyond the signing scheme described above.
- Replay protection uses a timestamp plus a check for already-processed signatures. Production systems would also use a nonce.
- Simple interest only (no compounding).
- Fresh key generation is a client/wallet responsibility. The demo CLI simulates it.

## Future Extensions

- A bank "external authentication" step before token release. The scope boundary is clean, so it can be added later as a function that sits before release without touching the core logic.

## Running the Project

*There is no code to run yet. Setup and run instructions will be added as the build phases are completed.*

## About

Built by Naushaba as a student project (SZABIST, Karachi), summer 2026.
