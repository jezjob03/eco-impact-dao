A decentralized autonomous organization built on the Stacks blockchain that enables citizens to democratically vote on and fund local sustainability initiatives using STX tokens.

## Overview

The Environmental Impact DAO empowers communities to take direct action on environmental challenges. Citizens can propose sustainability projects, vote on which initiatives to fund, and track the impact of their collective contributions. All governance and fund management happens transparently on-chain.

## Core Features

### Proposal System
- Community members can submit environmental project proposals
- Each proposal includes funding requirements, timeline, and expected impact metrics
- Proposals undergo a voting period before funding decisions are made

### Democratic Voting
- Token holders participate in governance through weighted voting
- Voting power is proportional to STX contributions
- Proposals require minimum quorum and approval thresholds to pass

### Treasury Management
- DAO treasury accumulates STX contributions from members
- Approved projects receive funding directly from the treasury
- All transactions are recorded on-chain for full transparency

### Member Management
- Citizens join by staking STX tokens to the DAO
- Members gain voting rights proportional to their stake
- Reputation system tracks participation and contribution history

### Project Lifecycle
- Proposals move through stages: submission, voting, funding, execution
- Project status updates are recorded on-chain
- Completed projects report outcomes and environmental impact

## Technical Architecture

**Smart Contract**: `eco-impact-dao.clar`

Built entirely in Clarity smart contract language with no external dependencies or cross-contract calls. The contract manages:
- Membership registry and voting power calculation
- Proposal creation, voting, and execution
- Treasury deposits and disbursements
- Governance parameters and thresholds

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing
- Basic understanding of Clarity language

### Installation

```bash
clarinet check
```

### Testing

```bash
clarinet test
```

## Governance Parameters

- **Minimum Proposal Stake**: Required STX to submit a proposal
- **Voting Period**: Duration for proposal voting (blocks)
- **Quorum Threshold**: Minimum participation required for valid vote
- **Approval Threshold**: Percentage of yes votes needed to pass
- **Maximum Funding**: Cap on STX per project proposal

## Use Cases

- Community solar panel installation funding
- Local tree planting and urban greening initiatives
- Water conservation infrastructure projects
- Waste reduction and recycling programs
- Clean energy transition projects
- Wildlife habitat restoration efforts

## Security Considerations

- All voting and fund transfers are atomic operations
- Only proposal creators can update their proposals before voting starts
- Funds are locked in treasury until proposals are approved
- Failed proposals return stakes to proposers
- Emergency pause mechanism for critical issues

## Contributing

This project follows standard Clarity development practices. All contributions should maintain code clarity, include comprehensive tests, and preserve the decentralized nature of the DAO.

## License

MIT License
