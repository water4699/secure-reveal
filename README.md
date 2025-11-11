# SecureReveal - Encrypted Survey System

SecureReveal is a privacy-preserving survey system built on FHEVM (Fully Homomorphic Encryption Virtual Machine). It allows users to create surveys, submit encrypted responses, and selectively decrypt results while maintaining data privacy on-chain.

## Features

- 🔒 **End-to-End Encryption**: All survey responses are encrypted using FHE before being stored on-chain
- 📊 **Survey Management**: Create and manage surveys with custom questions
- 🔐 **Selective Decryption**: Only authorized users can decrypt responses
- 🌐 **Web3 Integration**: Connect wallet via RainbowKit for seamless authentication
- ⛓️ **On-Chain Storage**: All data is stored securely on the blockchain

## Architecture

### Smart Contract (`SurveyReveal.sol`)

The core contract handles:
- Survey creation with customizable timeframes
- Encrypted response submission (3 questions per survey)
- Access control for decryption requests
- KMS integration for secure decryption

### Frontend Application

Built with:
- **React 19** + **TypeScript** for type-safe UI development
- **Vite** for fast development and optimized builds
- **RainbowKit** for wallet connection
- **Wagmi** for Ethereum interactions
- **Zama FHEVM SDK** for client-side encryption

## Quick Start (PowerShell)

Use the provided PowerShell script for easy setup:

```powershell
# Start all services (node + deploy + frontend)
.\start.ps1 -All

# Or start individual services:
.\start.ps1 -Node       # Start Hardhat node only
.\start.ps1 -Deploy     # Deploy contract only
.\start.ps1 -Frontend   # Start frontend only
.\start.ps1 -Test       # Run tests
```

## Getting Started

### Prerequisites

- Node.js >= 20
- npm >= 7.0.0
- MetaMask or compatible Web3 wallet
- For Sepolia deployment: Testnet ETH in your wallet

### Installation

1. Clone the repository:
```bash
cd secure-reveal
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
npx hardhat vars setup
```

Set the following variables:
- `PRIVATE_KEY`: Your wallet private key (preferred for Sepolia deployment)
- `MNEMONIC`: Your wallet mnemonic (fallback if PRIVATE_KEY not set)
- `INFURA_API_KEY`: Your Infura API key (for Sepolia testnet)
- `ETHERSCAN_API_KEY`: Your Etherscan API key (optional, for contract verification)

**Note**: PRIVATE_KEY takes precedence over MNEMONIC for Sepolia deployment. Use one or the other.

### Compile Contracts

```bash
npm run compile
```

### Run Tests

Local network tests:
```bash
npm test
```

Sepolia testnet tests:
```bash
npm run test:sepolia
```

### Deploy Contract

Deploy to local network:
```bash
npx hardhat deploy --network localhost
```

Deploy to Sepolia:
```bash
npx hardhat deploy --network sepolia
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Update contract address in `src/config/contract.ts` with your deployed contract address

4. Update WalletConnect project ID in `src/config/wagmi.ts` (get from https://cloud.walletconnect.com)

5. Start development server:
```bash
npm run dev
```

The frontend will be available at http://localhost:5173

## Usage Guide

### Creating a Survey

1. Connect your wallet using the button in the top-right corner
2. Navigate to the "Create Survey" tab
3. Enter a survey title and duration
4. Click "Create Survey"
5. Confirm the transaction in your wallet

### Submitting a Response

1. Connect your wallet
2. Go to "Submit Response" tab
3. Enter the survey ID (or select from list)
4. Answer the three questions:
   - Question 1: Do you like in-game ads? (Yes/No)
   - Question 2: Are you satisfied with difficulty? (Yes/No)
   - Question 3: Rate graphics (1-5)
5. Click "Submit Response (Encrypted)"
6. Your answers are encrypted client-side and submitted on-chain

### Viewing Responses

1. Connect your wallet
2. Go to "View Responses" tab
3. Enter survey ID and respondent address
4. View encrypted or decrypted responses
5. Request decryption if authorized (creator or respondent)

## Smart Contract Functions

### Core Functions

- `createSurvey()`: Create a new survey with questions and timeframe
- `submitResponse()`: Submit encrypted answers to a survey
- `requestDecryption()`: Request decryption of a response
- `getSurvey()`: Get survey details
- `getEncryptedResponse()`: Get encrypted response handles
- `getRevealedResponse()`: Get decrypted response (if available)

### View Functions

- `getSurveyCount()`: Get total number of surveys
- `hasResponded()`: Check if user has responded to a survey
- `isResponseRevealed()`: Check if a response has been decrypted

## Testing

The project includes comprehensive tests:

### Local Tests (`test/SurveyReveal.ts`)

- Survey creation
- Encrypted response submission
- Decryption and reveal
- Multiple user scenarios
- Access control validation

### Sepolia Tests (`test/SurveyRevealSepolia.ts`)

- End-to-end testing on testnet
- KMS decryption integration
- Real-world transaction flow

Run specific test file:
```bash
npx hardhat test test/SurveyReveal.ts
npx hardhat test test/SurveyRevealSepolia.ts --network sepolia
```

## Project Structure

```
secure-reveal/
├── contracts/              # Solidity smart contracts
│   └── SurveyReveal.sol   # Main survey contract
├── deploy/                 # Deployment scripts
│   └── deploy.ts
├── test/                   # Test files
│   ├── SurveyReveal.ts
│   └── SurveyRevealSepolia.ts
├── tasks/                  # Hardhat tasks
│   ├── accounts.ts
│   └── SurveyReveal.ts
├── frontend/              # React frontend application
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── config/        # Configuration files
│   │   ├── hooks/         # Custom hooks
│   │   ├── abi/           # Contract ABIs
│   │   └── App.tsx
│   └── public/
│       └── logo.svg       # SecureReveal logo
├── hardhat.config.ts      # Hardhat configuration
├── package.json
└── README.md
```

## Technology Stack

### Smart Contracts
- Solidity 0.8.27
- FHEVM (Fully Homomorphic Encryption)
- Hardhat development framework
- TypeChain for type generation

### Frontend
- React 19
- TypeScript
- Vite
- RainbowKit (wallet connection)
- Wagmi (Ethereum hooks)
- Zama FHEVM SDK
- Ethers.js

## Security Features

1. **FHE Encryption**: All responses are encrypted using Fully Homomorphic Encryption
2. **Access Control**: Only authorized users can decrypt responses
3. **On-Chain Privacy**: Encrypted data never leaves the blockchain in plaintext
4. **KMS Integration**: Secure key management for decryption
5. **Immutable Storage**: Survey data and responses are permanently stored

## Network Support

### Localhost (Development)
- Chain ID: 31337
- RPC: http://localhost:8545
- Uses Mock FHEVM SDK for local testing
- No real decryption (instant decryption simulation)

### Sepolia Testnet
- Chain ID: 11155111
- RPC: Infura (https://sepolia.infura.io/v3/{YOUR_API_KEY})
- Uses Zama KMS for real FHE decryption
- Requires testnet ETH for gas fees
- Deployed Contract: Check `deployments/sepolia/SurveyReveal.json`

**Switching Networks**: Update `ACTIVE_NETWORK` in `frontend/src/config/contract.ts`:
```typescript
export const ACTIVE_NETWORK: 'localhost' | 'sepolia' = 'localhost'; // or 'sepolia'
```

## Hardhat Tasks

Interact with deployed contracts using custom tasks:

```bash
# Create a survey
npx hardhat survey:create --title "My Survey" --network localhost

# Get survey details
npx hardhat survey:get --id 0 --network localhost

# Get survey count
npx hardhat survey:count --network localhost

# Submit response (for testing)
npx hardhat survey:submit --id 0 --network localhost
```

## Known Limitations

1. Fixed survey questions (3 questions demo)
2. Single response per user per survey
3. Decryption requires KMS availability
4. Gas costs for FHE operations are higher than standard transactions

## Future Enhancements

- [ ] Dynamic question creation
- [ ] Multiple question types (text, multiple choice, etc.)
- [ ] Aggregate statistics without full decryption
- [ ] Survey templates
- [ ] Response analytics dashboard
- [ ] IPFS integration for large survey data
- [ ] Multi-signature decryption
- [ ] Scheduled automatic decryption

## License

MIT License

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues and questions:
- Create an issue in the repository
- Check existing documentation
- Review test files for usage examples

## Acknowledgments

- Built with [Zama's FHEVM](https://github.com/zama-ai/fhevm)
- Inspired by privacy-preserving voting systems
- Uses [RainbowKit](https://www.rainbowkit.com/) for wallet connection

---

**Note**: This is a demonstration project. For production use, please conduct thorough security audits and testing.





