# 🏦 SimpleBank Smart Contract

## Overview  
The **SimpleBank** contract is a lightweight Solidity smart contract that allows users to **deposit, withdraw, and check balances of ETH** directly on-chain.  

It demonstrates the use of **mappings, payable functions, events, and access to balances**, making it an excellent example for learning Solidity while also being useful for simple financial dApps.  

---

## ✨ Features  

- **Deposit ETH** – Any user can deposit ETH into the bank.  
- **Withdraw ETH** – Users can withdraw their own ETH at any time.  
- **Track Balances** – Each user’s balance is stored in a mapping.  
- **Check Balances** – Users can check their own balance or anyone else’s.  
- **Events** – Emits `Deposit` and `Withdraw` events for tracking transactions.  

---

## 🔧 Contract Details  

- **Solidity Version:** `^0.8.24`  
- **License:** MIT  
- **Main Storage:**  
  - `mapping(address => uint256) balances` – tracks balances of users  

---

## 📜 Functions  

### `deposit() external payable`  
- Allows a user to deposit ETH into the contract.  
- Emits a `Deposit` event.  

### `withdraw(uint256 amount) external`  
- Withdraws a specified amount of ETH from the caller’s balance.  
- Requires that the caller has sufficient funds.  
- Emits a `Withdraw` event.  

### `getMyBalance() external view returns (uint256)`  
- Returns the balance of the caller.  

### `getBalanceOf(address user) external view returns (uint256)`  
- Returns the balance of any given address.  

---

## 🚀 Contract
0x3189429D4a79e8272afd2eff5012c82c134228D1

