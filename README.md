# POA System - Proof of Attendance on Sui

A blockchain-based proof of attendance system built with React and Sui Move smart contracts. This application enables secure, transparent, and immutable event attendance verification.

## Features

- **Participant Registration**: Connect Sui wallet and register for events
- **QR Code Generation**: Automatic QR code creation for verified participants
- **Admin Verification**: Scan and verify participant attendance on-chain
- **Blockchain Integration**: Full integration with Sui blockchain using Move modules
- **Responsive Design**: Beautiful UI that works on all devices

## Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development
- **TailwindCSS** with custom design system
- **shadcn/ui** components
- **QR Code Libraries**: qrcode.react for generation

### Blockchain
- **Sui Network** (Testnet)
- **Move Language** for smart contracts
- **Sui SDK** (@mysten/sui.js)

## Project Structure

```
poa-react/
├── src/
│   ├── components/
│   │   ├── RegistrationForm.tsx    # Participant registration
│   │   ├── QRCodeDisplay.tsx       # QR code display
│   │   └── AdminScanner.tsx        # Admin verification
│   ├── services/
│   │   └── suiService.ts          # Sui blockchain integration
│   ├── pages/
│   │   └── Index.tsx              # Main application page
│   └── index.css                  # Design system
└── move/                          # Move smart contracts (to be added)
    ├── Participant.move
    └── Move.toml
```

## Getting Started

### Prerequisites

1. **Node.js** (v16 or higher)
2. **Sui Wallet** browser extension
3. **Sui CLI** (for deploying Move modules)

### Installation

1. Clone the repository:
```bash
git clone <YOUR_GIT_URL>
cd poa-react
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

### Sui Blockchain Setup

1. **Deploy Move Module**:
   - Create your Move module in the `move/` directory
   - Deploy to Sui Testnet using Sui CLI
   - Update `VITE_SUI_PACKAGE_ID` in your environment

2. **Configure Environment**:
   Create a `.env` file:
   ```
   VITE_SUI_PACKAGE_ID=your_deployed_package_id
   ```

3. **Install Sui Wallet**:
   - Install the Sui Wallet browser extension
   - Create or import a wallet
   - Get testnet SUI from faucet: https://discord.gg/sui

## Usage

### For Participants

1. Click on "Participant" tab
2. Connect your Sui Wallet
3. Fill in your name and email
4. Click "Register & Generate QR"
5. Download your QR code for event check-in

### For Admins

1. Click on "Admin" tab
2. Connect your admin wallet
3. Enter participant transaction ID manually or scan QR code
4. Verify attendance on the blockchain

## Move Smart Contract

The Move module should implement:

```move
module poa::participant {
    struct Participant has key {
        id: UID,
        name: String,
        email: String,
        wallet_address: address,
        timestamp: u64,
        verified: bool,
    }

    public entry fun register_participant(
        name: String,
        email: String,
        ctx: &mut TxContext
    ) { /* ... */ }

    public entry fun verify_attendance(
        participant: &mut Participant,
        ctx: &mut TxContext
    ) { /* ... */ }
}
```

## Design System

The application uses a custom design system with:
- **Primary Color**: Deep blue (#0B5ED7)
- **Accent Color**: Vibrant cyan (#17B5BD)
- **Success Color**: Green for verification status
- **Gradients**: Smooth tech-inspired gradients
- **Shadows**: Soft shadows for depth
- **Animations**: Smooth transitions

## Security

- All data is validated before blockchain submission
- QR codes contain encrypted participant information
- Admin verification requires wallet signature
- Blockchain provides immutable attendance records

## Deployment

Deploy to Lovable:
```bash
# Visit https://lovable.dev
# Connect your project
# Click "Publish"
```

## Contributing

Contributions are welcome! Please ensure:
- TypeScript types are properly defined
- Components follow the design system
- Move contracts are tested on testnet

## License

MIT License

## Support

For issues or questions:
- GitHub Issues: [Your Repo]
- Sui Documentation: https://docs.sui.io
- Lovable Docs: https://docs.lovable.dev
