# EnSwap AMM

A constant-product automated market maker (AMM) on **Solana**, written in Rust with **Anchor**. Anyone can create a pool for two SPL tokens, provide liquidity for LP tokens, and swap against the pool's reserves.

- **Program ID (devnet):** [`F4dfAy46FYa11G28VkreEirfqdfPw3ptgmd8rwQffsYS`](https://explorer.solana.com/address/F4dfAy46FYa11G28VkreEirfqdfPw3ptgmd8rwQffsYS?cluster=devnet)
- **Frontend:** [github.com/Saiyan619/EnSwap](https://github.com/Saiyan619/EnSwap) · live at [enswapp.vercel.app](https://enswapp.vercel.app)

## Features

- **Permissionless pools:** pair any two SPL tokens and choose the swap fee.
- **Constant-product pricing:** `x · y = k`, with the fee kept in the reserves for liquidity providers.
- **LP tokens:** minted on deposit and burned on withdrawal. They represent a proportional claim on both reserves.
- **Slippage protection:** every swap, deposit and withdrawal takes a minimum, and the transaction reverts if it isn't met.
- **PDA-owned reserves:** the token vaults are controlled by a program-derived authority, never by a user key.

## How it works

### Swap

The fee is taken from the input. The output follows the constant-product formula, using integer maths (`u128`, rounded down):

```
amount_in_post_fee = amount_in × (10000 − fee_bps) / 10000
amount_out         = reserve_out × amount_in_post_fee / (reserve_in + amount_in_post_fee)
```

The full `amount_in` goes into the pool, so the fee stays in the reserves and grows the value of LP tokens.

### Add liquidity

| Case | LP minted | Tokens taken |
| --- | --- | --- |
| **First deposit** (both reserves are 0) | `isqrt(amount_a × amount_b)`, which must be greater than 1000. **1000 LP are burned** and locked forever. | The full `max_amount_a` and `max_amount_b`. This ratio sets the starting price. |
| **Later deposits** | `min(a × supply / reserve_a, b × supply / reserve_b)` | Only what matches the pool ratio: `lp × reserve / supply` of each token, never more than the maximums. |

Burning the minimum liquidity on the first deposit stops the first LP from manipulating the price of LP tokens.

### Withdraw liquidity

Burn `lp_tokens` and receive `lp_tokens × reserve / total_lp_supply` of each token.

## Instructions

| Instruction | Arguments | What it does |
| --- | --- | --- |
| `initialize_pool` | `fee: u16` (basis points) | Creates the pool account, the LP mint (6 decimals) and both reserve vaults. |
| `add_liquidity` | `max_amount_a: u64`, `max_amount_b: u64`, `min_lp_tokens: u64` | Deposits both tokens and mints LP tokens. It creates the user's LP token account if it's missing. |
| `swap` | `amount_in: u64`, `min_amount_out: u64` | Swaps one pool token for the other. |
| `withdraw_liquidity` | `lp_tokens: u64`, `min_amount_a: u64`, `min_amount_b: u64` | Burns LP tokens and returns both tokens. |

All amounts are in raw token units, with decimals already applied.

### Swap accounts: naming note

In `swap`, the reserve accounts are named from the **pool's** side:

- `token_reserve_src` is the reserve the user **receives from**. Its mint is the output token.
- `token_reserve_dst` is the reserve that **receives the user's input**. Its mint is the input token.

`mint_a` and `mint_b` must always be passed in the pool's stored order, whichever direction you're swapping.

## Accounts and PDAs

| Account | Seeds | Notes |
| --- | --- | --- |
| Pool | `["pool", mint_a, mint_b]` | Stores the fee, both mints, both reserves, the LP mint and the authority bump. |
| LP mint | `["lp_mint", pool]` | 6 decimals. Its mint authority is the pool authority. |
| Reserve A | `["reserve_a", pool]` | Token account for `mint_a`, owned by the pool authority. |
| Reserve B | `["reserve_b", pool]` | Token account for `mint_b`, owned by the pool authority. |
| Pool authority | `["authority", pool]` | Signs transfers out of the reserves and LP mints. |

User token accounts are associated token accounts (ATAs).

### `Pool` state

```rust
pub struct Pool {
    pub fee_bps: u16,
    pub mint_a: Pubkey,
    pub mint_b: Pubkey,
    pub token_reserve_a: Pubkey,
    pub token_reserve_b: Pubkey,
    pub lp_mint: Pubkey,
    pub sign_authority_bump: u8,
}
```

## Errors

| Error | Meaning |
| --- | --- |
| `InvalidFee` | Fee is above 10000 basis points |
| `InvalidMint` | Token account mint doesn't match |
| `InsufficientFunds` | Balance too low, or amount is 0 |
| `InvalidRatio` | Invalid funds ratio |
| `InsufficientTotalMintSupply` | First deposit would mint 1000 LP or fewer |
| `SlippageExceeded` | Result is below the minimum you set |
| `AmountTooSmall` | Deposit too small to transfer any tokens |
| `TooMuchRequired` | Required amount exceeds the maximum allowed |
| `Unauthorized` | Account isn't owned by the expected authority |
| `InvalidReserve` | Reserve account doesn't belong to this pool |
| `SameReserve` | Source and destination reserves are the same |
| `SameAccount` | Source and destination user accounts are the same |

## Integration notes

Worth knowing if you build a client:

- **Mint order matters.** The pool address depends on the order the mints were given at creation, so A/B and B/A are two different pools. Sort mints before creating a pool, and check both orders before assuming a pair has no pool.
- **The output token account must exist.** `swap` doesn't create the user's output account. Add a `createAssociatedTokenAccountIdempotent` instruction before the swap.
- **Balances are checked against the maximums.** `add_liquidity` requires the user to hold the full `max_amount_a` and `max_amount_b`, even if less ends up being transferred. Both of the user's token accounts must already exist.
- **The first deposit ignores `min_lp_tokens`.** The minimum is only enforced once the pool has liquidity.

## Getting started

### Prerequisites

- Rust **1.84+** (the program uses `u128::isqrt`)
- [Solana CLI](https://docs.solanalabs.com/cli/install)
- [Anchor CLI](https://www.anchor-lang.com/docs/installation)

### Build, test and deploy

```bash
git clone https://github.com/Saiyan619/enswap-amm.git
cd enswap-amm

anchor build
anchor test

# deploy to devnet
solana config set --url devnet
anchor deploy --provider.cluster devnet
```

After building, the IDL is in `target/idl/enswap_amm.json` and the TypeScript types are in `target/types/enswap_amm.ts`. Copy both into the frontend when the program changes.

## Disclaimer

This is an educational project deployed on **devnet**. It hasn't been audited, so don't use it with real funds.
