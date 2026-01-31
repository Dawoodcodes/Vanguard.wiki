# SubHub – User & Developer Wiki
## 1. Overview

SubHub is a decentralized, blockchain-based subscription platform that enables content creators to monetize premium content using smart contracts and ERC-20 tokens. Unlike traditional centralized subscription systems, SubHub removes intermediaries and enforces subscription rules transparently on-chain.

This wiki serves as a combined User and Developer documentation, explaining how to use the platform and how the system is designed, deployed, and secured.

## 2. System Architecture
### 2.1 High-Level Architecture

The SubHub ecosystem consists of the following components:

Frontend (Web3 Application) – User interface for creators and subscribers

MetaMask Wallet – Handles wallet connection, authentication, and transaction signing

SubToken ($SUB) – ERC-20 token used for subscription payments

SubHub Smart Contract – Core subscription and plan management logic

Ethereum Network (Sepolia Testnet) – Blockchain deployment environment

All critical operations such as plan creation, subscription handling, payment distribution, and subscription expiry enforcement are executed directly on-chain.

## 3. User Guide
### 3.1 Wallet Connection

SubHub uses Web3 wallets instead of traditional usernames and passwords.

# Steps:

Open the SubHub application

Click Connect Wallet

Approve the connection request in MetaMask

Result: Your wallet address becomes your authenticated identity on the platform.

## 3.2 Purchasing or Holding $SUB Tokens

To subscribe to any plan, users must hold sufficient $SUB tokens in their wallet. During testing, tokens may be minted or transferred directly to the wallet.

## 3.3 Viewing Subscription Plans

All active creator subscription plans are publicly visible on the dashboard. Each plan displays:

Price in $SUB tokens

Subscription duration

Creator wallet address

This ensures transparency and prevents hidden pricing or manipulation.

## 3.4 Subscribing to a Plan

Subscription follows the ERC-20 token approval standard and occurs in two steps:

Approve Tokens – User authorizes the SubHub contract to spend the required $SUB amount

Subscribe – User confirms the subscription transaction

Once confirmed, the subscription start time and expiry time are stored immutably on-chain.

## 3.5 Accessing Premium Content

Premium content is automatically unlocked when an active subscription exists. Access validation is performed by reading on-chain subscription data instead of relying on centralized databases.

## 3.6 Subscription Expiry & Renewal

When the subscription duration ends, access is automatically revoked. Users can renew a subscription only after the previous one expires, preventing overlapping or double subscriptions.

# 4. Creator Guide
## 4.1 Creating a Subscription Plan

Creators can create subscription plans by specifying:

Price in $SUB tokens

Duration (1–365 days)

Once created, plans are stored immutably on-chain.

## 4.2 Updating or Deactivating Plans

Creators can update pricing or duration for future subscribers or deactivate plans entirely. Existing subscribers remain unaffected, ensuring fairness and trust.

# 5. Developer Guide
## 5.1 Smart Contracts Overview

SubHub consists of two primary smart contracts:

SubToken.sol – ERC-20 token contract

SubHub.sol – Subscription management contract

Both contracts are written in Solidity and developed using Hardhat.

## 5.2 SubToken Contract

Key Functions:

mint(address, amount) – Owner-only token minting (testing/admin)

burn(amount) – Allows users to burn their tokens

approve(spender, amount) – Grants spending permission to contracts

The contract follows OpenZeppelin ERC-20 standards for security and compatibility.

## 5.3 SubHub Contract

Core Responsibilities:

Subscription plan creation and management

Subscription lifecycle handling

Payment distribution

Access validation

Important Functions:

createPlan()

subscribe()

renew()

deactivatePlan()

requestEmergencyWithdraw()

## 5.4 Platform Fee Logic

The platform fee is capped at 5% and enforced directly within the smart contract. Any attempt to exceed this limit automatically reverts the transaction.

## 5.5 Emergency Withdraw Mechanism

To protect against rug-pull scenarios, SubHub implements a delayed emergency withdrawal mechanism. Withdraw requests can be cancelled before execution, ensuring accountability and transparency.

# 6. Testing & Quality Assurance

SubHub was tested using a comprehensive test suite including:

Unit tests

Integration tests

Edge case testing

Security and attack simulations

Gas efficiency tests

Result: 69 test cases passed successfully with zero failures.

# 7. Security Considerations

The platform is protected against:

Reentrancy attacks

Double subscription attempts

Self-subscription abuse

Price manipulation

Rug-pull scenarios

All security constraints are enforced directly at the smart contract level.

# 8. Deployment Information

Network: Ethereum Sepolia Testnet

Contract Address: 0x32d8DD5DB3AAF1EC94632772eE797474B57Bbc43

Deployment Transaction Hash: 0x7cf9ce1e91d17929bb2d0f24160ba6b1b0523b16addf17b8e21e28da38f98e89

All transactions are publicly verifiable on the blockchain explorer.

9. Conclusion

SubHub is a secure, transparent, and decentralized subscription platform. This combined User and Developer Wiki supports both platform adoption and future development by clearly documenting system usage, architecture, and security guarantees.