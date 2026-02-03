# MyToken Smart Contract

## Overview
This project contains a simple ERC‑20 style token contract written in Solidity.  
It creates a token called **SanikaToken (SNK)** with a total supply of 1000 tokens.

## Features
- `balanceOf(address)` → Check token balance of any account.
- `transfer(address, value)` → Send tokens from one account to another.

## Tools Used
- Remix IDE (v1.5.1)
- Environment: Remix VM (London)
- Solidity Compiler: 0.8.x

## How to Run
1. Open [Remix IDE](https://remix.ethereum.org).
2. Create a new file `myToken.sol`.
3. Paste the contract code.
4. Compile with Solidity 0.8.x.
5. Deploy using **Remix VM (London)**.
6. Test balances and transfers using the provided accounts.

## Example
- Initial deployer balance: `1000`
- Transfer `100` tokens to another account
- Deployer balance: `900`
- Recipient balance: `100`
