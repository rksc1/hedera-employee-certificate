# Decentralized Employee Certificate System (Hedera)

A blockchain-based system to issue and verify employee certificates using Non-Fungible Tokens (NFTs) on Hedera Hashgraph.  
The system ensures certificates are **immutable, tamper-proof, and publicly verifiable** without relying on a central authority.

---

## 📌 Problem Statement
Traditional employee certificates are centralized, easy to forge, and difficult to verify across organizations. Manual verification processes are time-consuming and unreliable.

---

## 💡 Solution
This project uses **NFTs on Hedera Hashgraph** to represent employee certificates. Each certificate is minted as a unique NFT, with metadata stored on **IPFS** and an immutable reference stored on-chain, enabling secure and trustless verification.

---

## 🚀 Key Features
- NFT-based employee certificates using Hedera Token Service (HTS)
- Immutable certificate metadata stored via IPFS (Pinata)
- Secure minting and ownership transfer of certificates
- Public, on-chain verification of certificate ownership
- Fast finality and low transaction fees using Hedera

---

## 🧠 Architecture
- **Blockchain:** Hedera Hashgraph (Testnet)
- **Token Standard:** Non-Fungible Token (HTS)
- **Backend:** Node.js with Hedera JavaScript SDK
- **Off-chain Storage:** IPFS (Pinata)
- **Version Control:** Git & GitHub

---

## 🛠 Tech Stack
- Hedera Hashgraph
- Hedera Token Service (HTS)
- JavaScript / Node.js
- IPFS (Pinata)
- dotenv
- Git & GitHub

---

## 📁 Project Structure
hedera-employee-certificate/
├── backend/
│ ├── hedera/
│ │ ├── client.js
│ │ ├── createNFT.js
│ │ ├── mintNFT.js
│ │ └── transferNFT.js
│ └── ipfs/
│ └── uploadToIPFS.js
├── .env
├── README.md
├── package.json
