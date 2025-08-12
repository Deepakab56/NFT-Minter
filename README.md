# 🎨 NFT-Minter

This repository contains a Solana smart contract built using the Anchor framework that allows you to:

- Mint NFTs with name, symbol, and URI metadata
- Create Master Editions using Metaplex's Token Metadata program
- Mint fungible tokens using the same mint account logic

## 📦 Features

- **Anchor + Solana + Rust**
- Supports both NFT and token minting
- Integrates with:
  - `@metaplex-foundation/mpl-token-metadata`
  - `@solana/spl-token`
  - `anchor_spl::associated_token`

## 📁 Program Entry Points

### `mint_nft`

Creates:
- Mint Account (0 decimals)
- Associated Token Account
- Metadata Account
- Master Edition

```rust
pub fn mint_nft(
    ctx: Context<CreateToken>,
    nft_name: String,
    nft_symbol: String,
    nft_uri: String
) -> Result<()>
