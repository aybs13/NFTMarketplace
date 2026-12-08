# NFT Marketplace

A decentralized marketplace for **minting, listing, buying and reselling NFTs**, powered by a Solidity smart contract deployed on the **Polygon Amoy testnet**.

## Features

- Connect a wallet (MetaMask via Web3Modal), with automatic switching to Polygon Amoy
- Upload artwork to **IPFS (Pinata)** and mint it as an ERC-721 token
- List NFTs for sale with a configurable listing fee
- Buy NFTs directly on-chain
- Resell owned NFTs
- Pages for NFT details, collections, authors, search and account

## Smart contract

`contracts/NFTMarketplace.sol` — ERC-721 (OpenZeppelin) with a built-in marketplace:

| Function | Description |
| --- | --- |
| `createToken(tokenURI, price)` | Mint a new NFT and list it |
| `createMarketSale(tokenId)` | Buy a listed NFT |
| `resellToken(tokenId, price)` | Put an owned NFT back on sale |
| `fetchMarketItems()` | All NFTs currently for sale |
| `fetchMyNFTs()` / `fetchItemsListed()` | NFTs owned / listed by the caller |
| `updateListingPrice()` / `getListingPrice()` | Marketplace fee (owner only for update) |

Deployed address (Polygon Amoy): `0x620C57A2C821b4680090393891cA49Bd715c4813`

The Hardhat project for the contract lives in [NFTSmartcontract](https://github.com/aybs13/NFTSmartcontract).

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | Next.js 15, React, CSS Modules |
| Web3 | ethers.js, Web3Modal |
| Storage | IPFS via Pinata |
| Contract | Solidity, OpenZeppelin, Hardhat |
| Network | Polygon Amoy testnet |

## Running locally

```bash
git clone https://github.com/aybs13/NFTMarketplace.git
cd NFTMarketplace
npm install
npm run dev   # http://localhost:3000
```

You need MetaMask with some test MATIC on Polygon Amoy (available from a Polygon faucet). To use your own contract, deploy it with Hardhat and update `Context/constants.js`.

## Roadmap

- [ ] Unit tests for the contract (Hardhat + Chai)
- [ ] Public demo deployment
- [ ] Move the Pinata credentials to environment variables (`.env.local`)

## Author

**Ayub Rantesalu** — [GitHub](https://github.com/aybs13) · ayubrantesalu7@gmail.com
