# 🎯 Bounty Board Smart Contract

A decentralized bounty board built on Stacks blockchain where users can post tasks, claim bounties, and resolve disputes through community voting.

## ✨ Features

- **Create Bounties**: Post tasks with STX rewards 💰
- **Claim Tasks**: Pick up available bounties 🙋
- **Submit Completion**: Mark work as done ✅
- **Approve Completion**: Creators release payment 👍
- **Dispute Resolution**: Community voting for conflicts ⚖️
- **Cancel Bounties**: Refund unclaimed tasks 🔙

## 🚀 Quick Start

### Prerequisites

- Clarinet installed
- Stacks wallet with testnet STX

### Installation

```bash
clarinet new my-bounty-project
cd my-bounty-project/contracts
# Copy bounty-board.clar into contracts folder
```

## 📖 Usage Guide

### Creating a Bounty

```clarity
(contract-call? .bounty-board create-bounty 
  "Build a website" 
  "Need a landing page with responsive design" 
  u1000000)
```

Returns the bounty ID.

### Claiming a Bounty

```clarity
(contract-call? .bounty-board claim-bounty u0)
```

### Submitting Completion

```clarity
(contract-call? .bounty-board submit-completion u0)
```

### Approving Work

```clarity
(contract-call? .bounty-board approve-completion u0)
```

This releases the STX reward to the claimer.

### Initiating a Dispute

If there's disagreement about completion:

```clarity
(contract-call? .bounty-board initiate-dispute u0)
```

### Voting on Disputes

Community members vote:

```clarity
(contract-call? .bounty-board vote-on-dispute u0 true)
```

`true` = vote for claimer, `false` = vote for creator

### Resolving Disputes

After at least 3 votes for one side:

```clarity
(contract-call? .bounty-board resolve-dispute u0)
```

Majority wins and receives the reward.

### Cancelling a Bounty

Only unclaimed bounties can be cancelled:

```clarity
(contract-call? .bounty-board cancel-bounty u0)
```

## 🔍 Read-Only Functions

### Get Bounty Details

```clarity
(contract-call? .bounty-board get-bounty u0)
```

### Get Dispute Tally

```clarity
(contract-call? .bounty-board get-dispute-tally u0)
```

### Check Vote

```clarity
(contract-call? .bounty-board get-dispute-vote u0 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## 🏗️ Contract Architecture

**Data Maps:**
- `bounties`: Stores all bounty information
- `dispute-votes`: Tracks individual votes
- `dispute-tallies`: Aggregates dispute votes

**Error Codes:**
- `u100`: Owner only
- `u101`: Not found
- `u102`: Already claimed
- `u103`: Not claimer
- `u104`: Already completed
- `u105`: Insufficient funds
- `u106`: Invalid amount
- `u107`: Bounty active
- `u108`: Not in dispute
- `u109`: Already in dispute
- `u110`: Already voted
- `u111`: Cannot vote on own dispute
- `u112`: Already resolved

## 🧪 Testing

Create a test file in `tests/bounty-board_test.ts`:

```typescript
import { Clarinet, Tx, Chain, Account, types } from 'https://deno.land/x/clarinet@v1.0.0/index.ts';
import { assertEquals } from 'https://deno.land/std@0.90.0/testing/asserts.ts';

Clarinet.test({
    name: "Can create and claim bounty",
    async fn(chain: Chain, accounts: Map<string, Account>) {
        const deployer = accounts.get('deployer')!;
        const user = accounts.get('wallet_1')!;
        
        let block = chain.mineBlock([
            Tx.contractCall('bounty-board', 'create-bounty', 
                [types.ascii("Test"), types.ascii("Description"), types.uint(1000)], 
                deployer.address),
            Tx.contractCall('bounty-board', 'claim-bounty', 
                [types.uint(0)], 
                user.address),
        ]);
        
        assertEquals(block.receipts.length, 2);
        assertEquals(block.receipts[0].result.expectOk(), 'u0');
        assertEquals(block.receipts[1].result.expectOk(), 'true');
    },
});
```

Run tests:

```bash
clarinet test
```

## 🛡️ Security Considerations

- Funds are held in contract until completion approval or dispute resolution
- Only creators can approve completion or cancel unclaimed bounties
- Only claimers can submit completion
- Disputes require minimum 3 votes to resolve
- **Creators and claimers cannot vote on their own disputes**
- Each address can vote once per dispute
- Re-entrancy protection: state updated before transfers
- Bounties cannot be modified after resolution

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📝 License

MIT License - feel free to use this contract in your projects.

## 🌟 What This Teaches

- **Proof-of-Completion**: Demonstrates how to verify task completion on-chain
- **Dispute Arbitration**: Shows community-driven conflict resolution
- **Escrow Patterns**: Safe fund handling between parties
- **State Management**: Complex contract state with multiple conditions

---

Built with ❤️ on Stacks blockchain