# ChronoRealm Gaming Protocol

[![Stacks](https://img.shields.io/badge/Stacks-2.1-purple)](https://stacks.org)
[![Clarity](https://img.shields.io/badge/Clarity-Smart%20Contract-blue)](https://clarity-lang.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

ChronoRealm is an innovative blockchain-powered gaming ecosystem built on Stacks Layer 2 that enables seamless cross-game progression, tokenized achievements, and player-driven economies across multiple virtual dimensions. The protocol leverages Bitcoin's proven security foundation while delivering instant gameplay responses.

## Features

### 🎮 Core Gaming Features

- **Cross-Game Progression**: Persistent character advancement across different game worlds
- **Tokenized Achievements**: Verifiable digital artifacts with provable scarcity
- **Decentralized Tournaments**: Transparent reward systems with community governance
- **Virtual Realm Ownership**: Player-driven economies and governance systems
- **Cryptocurrency Rewards**: Skill-based earning mechanisms

### 🏗️ Technical Architecture

- **NFT System**: Dual NFT tokens for artifacts and avatars
- **Experience System**: Level-based progression with configurable requirements
- **Realm Management**: Multi-dimensional game world creation and management
- **Leaderboard System**: Competitive ranking and achievement tracking
- **Access Control**: Role-based permissions for protocol administration

## Smart Contract Architecture

### Data Structures

#### NFT Tokens

- `chrono-artifact`: Represents in-game items and collectibles
- `chrono-avatar`: Represents player characters

#### Core Maps

- `artifact-metadata`: Stores artifact properties, rarity, and power levels
- `avatar-registry`: Manages avatar progression and equipped items
- `chrono-realms`: Virtual world definitions and requirements
- `player-leaderboard`: Competitive rankings and statistics

### Key Constants

```clarity
;; Game Mechanics
MAX-LEVEL: u100
MAX-EXPERIENCE-PER-LEVEL: u1000
BASE-EXPERIENCE-REQUIRED: u100
MAX-LEADERBOARD-ENTRIES: u50

;; Rarity Levels
"common", "uncommon", "rare", "epic", "legendary"
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v1.7.0+
- [Node.js](https://nodejs.org/) v16.0.0+
- [Stacks Wallet](https://www.hiro.so/wallet) for testnet interactions

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/colehary/chrono-realm.git
   cd chrono-realm
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify contract syntax**

   ```bash
   clarinet check
   ```

4. **Run tests**

   ```bash
   npm test
   ```

### Project Structure

```text
chrono-realm/
chrono-realm/
├── contracts/
│   └── chrono-realm.clar      # Main smart contract
├── tests/
│   └── chrono-realm.test.ts   # Contract test suite
├── settings/
│   ├── Devnet.toml           # Local development config
│   ├── Testnet.toml          # Testnet deployment config
│   └── Mainnet.toml          # Mainnet deployment config
├── Clarinet.toml             # Project configuration
└── package.json              # Node.js dependencies
```

## Usage Examples

### Protocol Initialization

```clarity
;; Initialize the protocol with entry fee
(contract-call? .chrono-realm initialize-protocol u50)

;; Add protocol administrator
(contract-call? .chrono-realm add-protocol-admin 'SP1HTBVD3JG9C05J7HBJTHGR0GGW7KX17ECZZJ)
```

### Avatar Creation

```clarity
;; Create a new avatar with realm access
(contract-call? .chrono-realm create-avatar 
  "DragonSlayer" 
  (list u1 u2 u3))
```

### Artifact Minting

```clarity
;; Mint a legendary artifact
(contract-call? .chrono-realm mint-chrono-artifact
  "Excalibur"
  "A legendary sword of immense power"
  "legendary"
  u950
  u1
  (list "fire-damage" "critical-strike" "vampire"))
```

### Realm Creation

```clarity
;; Create a new virtual realm
(contract-call? .chrono-realm create-chrono-realm
  "Shadow Dimension"
  "A dark realm where only the strongest survive"
  u500)
```

## API Reference

### Public Functions

#### Protocol Management

- `initialize-protocol(entry-fee: uint)` - Initialize protocol with fee structure
- `add-protocol-admin(admin: principal)` - Grant administrative privileges

#### Avatar System

- `create-avatar(name: string-ascii, realm-access: list)` - Create player avatar
- `update-avatar-experience(avatar-id: uint, experience-gained: uint)` - Add experience points

#### Artifact Management

- `mint-chrono-artifact(...)` - Create new game artifacts
- `transfer-artifact(token-id: uint, recipient: principal)` - Transfer ownership

#### Realm Operations

- `create-chrono-realm(...)` - Establish new game worlds
- `update-player-score(player: principal, new-score: uint)` - Update leaderboard

### Read-Only Functions

- `get-avatar-details(avatar-id: uint)` - Retrieve avatar information
- `get-artifact-details(token-id: uint)` - Get artifact metadata
- `get-realm-details(realm-id: uint)` - Fetch realm specifications
- `get-player-stats(player: principal)` - Access player statistics
- `is-protocol-admin(user: principal)` - Check administrative status

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u1 | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| u2 | `ERR-INVALID-ASSET` | Asset does not exist |
| u3 | `ERR-INSUFFICIENT-FUNDS` | Inadequate balance |
| u4 | `ERR-TRANSFER-FAILED` | Transfer operation failed |
| u5 | `ERR-LEADERBOARD-FULL` | Maximum entries reached |
| u6 | `ERR-ALREADY-REGISTERED` | Player already exists |
| u10 | `ERR-PLAYER-NOT-FOUND` | Player does not exist |
| u11 | `ERR-AVATAR-NOT-FOUND` | Avatar does not exist |
| u12 | `ERR-REALM-NOT-FOUND` | Realm does not exist |
| u18 | `ERR-MAX-LEVEL-REACHED` | Maximum level achieved |

## Testing

The project includes comprehensive test coverage using Vitest and TypeScript.

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Check contract syntax
clarinet check
```

### Test Categories

- **Unit Tests**: Individual function validation
- **Integration Tests**: Cross-function interactions
- **Error Handling**: Exception and edge case testing
- **Gas Optimization**: Performance and cost analysis

## Deployment

### Testnet Deployment

1. **Configure testnet settings**

   ```toml
   # settings/Testnet.toml
   [network]
   name = "testnet"
   ```

2. **Deploy contract**

   ```bash
   clarinet deploy --testnet
   ```

### Mainnet Deployment

1. **Update mainnet configuration**

   ```toml
   # settings/Mainnet.toml
   [network]
   name = "mainnet"
   ```

2. **Deploy to mainnet**

   ```bash
   clarinet deploy --mainnet
   ```

## Gas Optimization

The contract is optimized for gas efficiency:

- **Batch Operations**: Multiple actions in single transactions
- **Efficient Data Structures**: Minimal storage overhead
- **Lazy Evaluation**: Compute values only when needed
- **Memory Management**: Optimized map and list operations

## Security Considerations

- ✅ **Access Control**: Role-based permission system
- ✅ **Input Validation**: Comprehensive parameter checking
- ✅ **Overflow Protection**: Safe arithmetic operations
- ✅ **Re-entrancy Guards**: Protected state modifications
- ✅ **Error Handling**: Graceful failure management

## Roadmap

### Phase 1: Core Protocol (Current)

- [x] Basic NFT system implementation
- [x] Avatar creation and management
- [x] Artifact minting and trading
- [x] Realm creation system

### Phase 2: Advanced Features

- [ ] Tournament bracket system
- [ ] Cross-realm artifact trading
- [ ] Governance token integration
- [ ] Advanced achievement system

### Phase 3: Ecosystem Expansion

- [ ] Third-party game integration APIs
- [ ] Mobile application support
- [ ] Layer 2 scaling optimizations
- [ ] Cross-chain bridge protocols

## Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- Follow Clarity best practices and conventions
- Include comprehensive test coverage
- Document all public functions
- Use descriptive variable and function names

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Stacks Foundation** for the robust blockchain infrastructure
- **Clarity Language** for secure smart contract development
- **Bitcoin Network** for providing the security foundation
- **Open Source Community** for continuous inspiration and support
