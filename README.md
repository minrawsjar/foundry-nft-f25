# Foundry NFT Project

This repository is part of **Lesson 11: Foundry NFT** in the Cyfrin Foundry Solidity curriculum.  
It demonstrates how to **create, test, and deploy two types of NFTs** using [Foundry](https://book.getfoundry.sh/):

1. **IPFS NFT** – Token metadata and images stored off-chain using IPFS.  
2. **SVG NFT** – Fully on-chain NFT with Base64-encoded SVG images and metadata.

---

## 📌 Project Overview

- Implementation of **two NFT standards**:
  - Off-chain metadata storage (IPFS-based).
  - Fully on-chain storage (SVG + metadata).
- Built with **Solidity**, **Foundry**, and **OpenZeppelin**.
- Includes:
  - Unit & forked tests  
  - Local deployment (Anvil)  
  - Testnet deployment (Sepolia)  
  - Gas snapshots and formatting utilities  

This project teaches the fundamental differences between **off-chain vs. on-chain NFT storage**.

---

## 🛠️ Tech Stack

- **Solidity** – Smart contracts  
- **Foundry (Forge & Cast)** – Development, testing, deployment  
- **OpenZeppelin** – Standardized contract libraries  
- **Anvil** – Local Ethereum node  
- **Sepolia Testnet** – Public Ethereum testnet  

---

## 🔬 Testing

Run tests locally:

```bash
forge test
