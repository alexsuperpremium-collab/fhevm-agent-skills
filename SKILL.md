---
name: fhevm-development
description: Complete guide for building confidential smart contracts using Zama Protocol's FHEVM with encrypted operations and confidential token standards
version: 1.0.0
author: Alex Super Premium
license: MIT
metadata:
  hermes:
    tags: [FHEVM, Zama, Confidential, Smart Contracts, FHE, Encryption]
    homepage: https://github.com/alexsuperpremium-collab/fhevm-agent-skills
prerequisites:
  commands: [node, npm, git]
---

# FHEVM Development Skill

This skill enables AI agents to build confidential smart contracts using Zama Protocol's Fully Homomorphic Encryption Virtual Machine (FHEVM).

## 🎯 Overview

FHEVM allows developers to write smart contracts with encrypted operations, enabling confidential computations on blockchain while preserving privacy.

## 🛠️ Environment Setup

### Prerequisites

**Install Node.js and npm:**
```bash
# Check if Node.js is installed
node --version
npm --version
```

**Clone FHEVM Hardhat Template:**
```bash
git clone https://github.com/zama-ai/fhevm-hardhat-template
cd fhevm-hardhat-template
npm install
```

**Verify Setup:**
```bash
npm run compile
npm run test
```

## 🔐 Core Concepts

### Encrypted Types

FHEVM introduces encrypted data types:
- `euint8`, `euint16`, `euint32`, `euint64` - Encrypted unsigned integers
- `ebool` - Encrypted boolean
- `eaddress` - Encrypted address

### Basic Operations

**Arithmetic Operations:**
```solidity
euint8 a = TFHE.asEuint8(5);
euint8 b = TFHE.asEuint8(3);
euint8 sum = TFHE.add(a, b);
euint8 product = TFHE.mul(a, b);
```

**Comparison Operations:**
```solidity
ebool isGreater = TFHE.gt(a, b);
ebool isEqual = TFHE.eq(a, b);
```

## 📝 Contract Development

### Basic Confidential Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@zama-ai/fhevm/contracts/TFHE.sol";

contract ConfidentialCounter {
    euint32 private count;
    
    function increment() public {
        count = TFHE.add(count, TFHE.asEuint32(1));
    }
    
    function getCount() public view returns (euint32) {
        return count;
    }
}
```

### Access Control

**Using FHE.allow for decryption:**
```solidity
function getDecryptedCount(address user) public view returns (uint32) {
    require(TFHE.isInitialized(count), "Counter not initialized");
    return TFHE.decrypt(FHE.allow(count, user));
}
```

## 🧪 Testing

### Hardhat Test Setup

```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("ConfidentialCounter", function () {
  it("Should increment encrypted counter", async function () {
    const Counter = await ethers.getContractFactory("ConfidentialCounter");
    const counter = await Counter.deploy();
    
    await counter.increment();
    
    // Test that contract functions work
    const tx = await counter.increment();
    await tx.wait();
  });
});
```

## 🌐 Frontend Integration

### fhevmjs Setup

```javascript
import { FhevmInstance } from "fhevmjs";

// Initialize FHEVM instance
const instance = await FhevmInstance.create({
  chainId: 11155111, // Sepolia testnet
  publicKey: "...", // FHE public key
});

// Interact with confidential contract
const contract = new ethers.Contract(contractAddress, abi, signer);
const encryptedResult = await contract.getCount();
```

## 🚀 Deployment

### Deploy to Sepolia Testnet

```bash
# Set up environment variables
export SEPOLIA_RPC_URL="your_rpc_url"
export PRIVATE_KEY="your_private_key"

# Deploy
npx hardhat run scripts/deploy.js --network sepolia
```

### Deployment Script

```javascript
// scripts/deploy.js
async function main() {
  const ConfidentialCounter = await ethers.getContractFactory("ConfidentialCounter");
  const counter = await ConfidentialCounter.deploy();
  
  console.log("ConfidentialCounter deployed to:", counter.address);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

## ⚠️ Common Pitfalls

### Anti-patterns to Avoid

1. **View functions with encrypted values:**
   ```solidity
   // ❌ Wrong
   function getSecret() public view returns (euint32) {
       return secret;
   }
   
   // ✅ Correct
   function getSecret(address user) public view returns (uint32) {
       return TFHE.decrypt(FHE.allow(secret, user));
   }
   ```

2. **Missing FHE.allow:**
   ```solidity
   // ❌ Wrong - no access control
   function getBalance() public view returns (uint32) {
       return TFHE.decrypt(balance);
   }
   ```

## 🎯 Advanced Patterns

### Confidential Voting System

```solidity
contract ConfidentialVoting {
    mapping(address => euint32) private votes;
    euint32 private totalVotes;
    
    function vote(euint32 choice) public {
        votes[msg.sender] = choice;
        totalVotes = TFHE.add(totalVotes, TFHE.asEuint32(1));
    }
    
    function getResult() public view returns (euint32) {
        // Encrypted vote counting logic
        return totalVotes;
    }
}
```

### ERC-7984 Confidential Token

```solidity
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@zama-ai/fhevm/contracts/TFHE.sol";

contract ConfidentialToken {
    mapping(address => euint32) private balances;
    
    function transfer(address to, euint32 amount) public {
        euint32 senderBalance = balances[msg.sender];
        require(TFHE.le(amount, senderBalance), "Insufficient balance");
        
        balances[msg.sender] = TFHE.sub(senderBalance, amount);
        balances[to] = TFHE.add(balances[to], amount);
    }
}
```

## 📚 References

- [Zama FHEVM Documentation](https://docs.zama.org/fhevm/)
- [FHEVM Hardhat Template](https://github.com/zama-ai/fhevm-hardhat-template)
- [OpenZeppelin Confidential Contracts](https://github.com/OpenZeppelin/confidential-contracts)

---

*This skill enables AI agents to build production-ready confidential smart contracts with proper encryption, access control, and testing.*