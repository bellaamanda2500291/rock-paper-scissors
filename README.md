# Rock Paper Scissors Smart Contract

A decentralized rock-paper-scissors game implementation using Clarity smart contracts on the Stacks blockchain.

## Overview

This project implements a two-player rock-paper-scissors game with on-chain winner determination. The game consists of two main smart contracts:

- **game-matcher**: Handles player matching and game initialization
- **move-validator**: Validates player moves and determines game winners

## Game Rules

1. Two players can join a game
2. Each player submits their move (rock, paper, or scissors) 
3. Moves are revealed simultaneously
4. Winner is determined based on standard rock-paper-scissors rules:
   - Rock beats Scissors
   - Scissors beats Paper  
   - Paper beats Rock
   - Same moves result in a tie

## Smart Contracts

### game-matcher.clar
Responsible for:
- Player registration and matching
- Game state management
- Move commitment handling

### move-validator.clar
Responsible for:
- Move validation and verification
- Winner determination logic
- Result processing

## Development Setup

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- Node.js and npm (for testing)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd rock-paper-scissors
```

2. Install dependencies:
```bash
npm install
```

### Testing

Run the test suite:
```bash
clarinet test
```

Check contract syntax:
```bash
clarinet check
```

## Usage

### Deploy Contracts
```bash
clarinet deploy
```

### Interact with Contracts
Use the Clarinet console to interact with deployed contracts:
```bash
clarinet console
```

## Project Structure

```
├── contracts/
│   ├── game-matcher.clar
│   └── move-validator.clar
├── tests/
│   ├── game-matcher_test.ts
│   └── move-validator_test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run `clarinet check` to validate syntax
6. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).