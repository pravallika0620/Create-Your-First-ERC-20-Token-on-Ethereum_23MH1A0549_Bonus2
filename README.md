MyToken (MTK)
Overview

MyToken is a simple ERC-20 compatible token built on the Ethereum blockchain for learning and practice purposes.
This project demonstrates the core concepts of Ethereum smart contracts, token standards, balance tracking, allowances, and event emission using Solidity and Remix IDE.

Token Details
Token Name: MyToken
Symbol: MTK
Decimals: 18
Total Supply: 1,000,000 MTK
Standard: ERC-20
Solidity Version: 0.8.x

All tokens are minted and assigned to the contract deployer during deployment.

Features

- ERC-20 standard compliant token
- Transfer tokens between Ethereum addresses
- Approve third-party spending using allowances
- Delegated transfers using transferFrom
- Balance tracking for each address
- Event emission (Transfer, Approval) for transparency
- Input validation (zero address, balance checks, allowance checks)

Project Structure
my-token/
├── contracts/
│   └── MyToken.sol
├── screenshots/
│   ├── compilation.png
│   ├── deployment.png
│   ├── token-info.png
│   ├── balance-check.png
│   ├── transfer-test.png
│   ├── approve-test.png
│   ├── transferFrom-test.png
│   └── events.png
└── README.md

How to Deploy the Contract
-Open Remix IDE: https://remix.ethereum.org
-Create a new file named MyToken.sol inside the contracts folder
-Paste the smart contract code into the file
-Select Solidity compiler version 0.8.x
-Compile the contract (no errors or warnings)
-Open Deploy & Run Transactions tab
-Select Remix VM as the environment

Enter the total supply in the constructor
1000000000000000000000000

Click Deploy

Confirm the contract appears under Deployed Contracts

How to Use the Token
Check Balance
balanceOf(address account) → uint256

Transfer Tokens
transfer(address to, uint256 amount) → bool

Approve Token Spending
approve(address spender, uint256 amount) → bool

Transfer Tokens on Behalf of Owner
transferFrom(address from, address to, uint256 amount) → bool

Check Allowance
allowance(address owner, address spender) → uint256

Testing Performed

✔ Verified successful contract compilation

✔ Deployed contract on Remix VM

✔ Checked token metadata (name, symbol, decimals, total supply)

✔ Verified initial balance of deployer

✔ Tested token transfer between accounts

✔ Tested approve and allowance mechanism

✔ Tested transferFrom delegated transfers

✔ Verified event emission (Transfer, Approval)

✔ Tested edge cases (zero address, insufficient balance, missing approval)

Events Emitted

Transfer – Emitted when tokens are transferred

Approval – Emitted when allowance is set

These events ensure transparency and compatibility with wallets and block explorers.

What I Learned

Basics of writing smart contracts in Solidity

Understanding the ERC-20 token standard

How token balances and allowances work

Deploying and testing contracts using Remix IDE

Importance of events and input validation in smart contracts

Hands-on experience with blockchain development workflow# Create-Your-First-ERC-20-Token-on-Ethereum_23MH1A0549_Bonus2