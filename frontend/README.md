# SecureReveal Frontend

This is the frontend application for the SecureReveal encrypted survey system.

## Features

- Connect wallet using RainbowKit
- Create encrypted surveys
- Submit encrypted responses using FHE
- View and decrypt survey responses
- Modern, responsive UI

## Setup

1. Install dependencies:
```bash
npm install
```

2. Update the contract address in `src/config/contract.ts` after deploying the contract

3. Update the WalletConnect project ID in `src/config/wagmi.ts`

4. Start the development server:
```bash
npm run dev
```

The app will be available at http://localhost:3000

## Build for Production

```bash
npm run build
```

## Technology Stack

- React 19
- TypeScript
- Vite
- RainbowKit (wallet connection)
- Wagmi (Ethereum interactions)
- Zama FHEVM SDK (encryption)
- Ethers.js

## How It Works

1. **Create Survey**: Survey creators define questions and duration
2. **Submit Response**: Users submit encrypted answers using FHE
3. **View Responses**: Encrypted responses are stored on-chain
4. **Decrypt**: Authorized users can request decryption through KMS





