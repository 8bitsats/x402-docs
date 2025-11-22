X402 Token Burning Payment System
Overview
This platform now includes a comprehensive x402 token burning mechanism where users pay for AI services (text inference, image generation, video generation) with x402 tokens that are automatically burned using the Helius DAS API.

Architecture
Components
Solana Services (src/services/solana/)

connection.ts - Solana connection with Helius RPC
burnToken.ts - Token transfer to treasury and direct burning with account closing
treasuryBurn.ts - Treasury-side burn functions using Helius DAS API
paymentService.ts - Payment processing with treasury transfers
Database Tracking (src/services/)

burnTracking.ts - Database logging for all burns
Database table: token_burns
UI Components (src/components/)

BurnHistory.tsx - Display user burn history and statistics
Type Definitions (src/types/)

solana.ts - Solana-related types and constants
database.ts - Database types for burn tracking
Pricing Structure
Configured in src/types/solana.ts:

export const PRICING = {
  TEXT_INFERENCE: {
    cost_per_1k_tokens: 10,  // 10 X402 per 1000 tokens
  },
  IMAGE_GENERATION: {
    cost_per_image: 100,      // 100 X402 per image
  },
  VIDEO_GENERATION: {
    cost_per_video: 500,      // 500 X402 per video
  },
};

Environment Variables
Required environment variables (add to .env):

# Helius Configuration (choose one)
VITE_HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
# OR
VITE_HELIUS_API_KEY=your_helius_api_key
# Treasury Wallet (receives burned tokens)
VITE_TREASURY_WALLET=H6STgk234udes1UeRYRETGiKpN4prwcTrtbe3yrPbc71
# Admin Wallet
VITE_ADMIN_WALLET=H6STgk234udes1UeRYRETGiKpN4prwcTrtbe3yrPbc71

Usage Examples
1. Process Payment for Image Generation
import { PaymentService } from './services/solana/paymentService';
import { useWallet } from '@solana/wallet-adapter-react';
const { publicKey, signTransaction } = useWallet();
// Define wallet adapter
const wallet = {
  publicKey,
  signTransaction
};
// Calculate cost
const cost = PaymentService.calculateCost({
  featureType: 'image_generation',
  numImages: 1
});
// Check balance first
const balanceCheck = await PaymentService.checkSufficientBalance(
  publicKey,
  cost
);
if (!balanceCheck.sufficient) {
  console.error(`Need ${balanceCheck.shortfall} more X402 tokens`);
  return;
}
// Process payment and execute generation
const result = await PaymentService.executeWithPayment(
  wallet,
  {
    featureType: 'image_generation',
    numImages: 1
  },
  async () => {
    // Your image generation logic here
    const image = await generateImage(prompt);
    return image;
  }
);

2. Process Payment for Text Inference
const result = await PaymentService.executeWithPayment(
  wallet,
  {
    featureType: 'text_inference',
    estimatedTokens: 2000  // 2000 tokens = 20 X402
  },
  async () => {
    const response = await sendMessage(messages);
    return response;
  }
);

3. Manual Burn (Direct Token Burn with Account Close)
import { burnX402Tokens } from './services/solana/burnToken';
// Burn tokens and optionally close the token account to recover rent
const burnResult = await burnX402Tokens(wallet, 100, true);
if (burnResult.success) {
  console.log(`Burned 100 X402: ${burnResult.signature}`);
  console.log(`Token account closed, rent recovered`);
} else {
  console.error(`Burn failed: ${burnResult.error}`);
}

4. Check Token Balance
import { getX402TokenAccountBalance } from './services/solana/burnToken';
const balance = await getX402TokenAccountBalance(publicKey);
console.log(`Balance: ${balance} X402`);

Database Tracking
All token burns are automatically tracked in the token_burns table:

Tracking a Burn
import { BurnTrackingService } from './services/burnTracking';
await BurnTrackingService.trackBurn({
  wallet_address: 'user_wallet_address',
  amount: 100,
  feature_type: 'image_generation',
  transaction_signature: 'solana_tx_signature',
  success: true,
  metadata: {
    numImages: 1,
    timestamp: Date.now()
  }
});

Getting User Burn History
const burns = await BurnTrackingService.getUserBurns(walletAddress, 50);

Getting Burn Statistics
const stats = await BurnTrackingService.getBurnStats(walletAddress);
console.log(`Total Burned: ${stats.total_amount_burned} X402`);
console.log(`Image Gen Burns: ${stats.by_feature.image_generation.amount}`);

UI Integration
Display Burn History
import { BurnHistory } from './components/BurnHistory';
function Dashboard() {
  return (
    <div>
      <h1>My Dashboard</h1>
      <BurnHistory />
    </div>
  );
}

The BurnHistory component automatically:

Displays total burns and amount burned
Shows breakdown by feature type
Lists recent burn transactions with Solana Explorer links
Refreshes when wallet changes
Integration Flow
Complete Payment Flow
1. User initiates AI service (image generation, text inference, etc.)
2. System calculates cost based on usage
3. PaymentService checks user balance
4. If sufficient:
   a. Transfer tokens from user wallet to treasury
   b. Record transfer in database
   c. Execute AI service
   d. Treasury burns tokens using Helius DAS API
   e. Return result to user
5. If insufficient:
   a. Show error with shortfall amount
   b. Prompt user to acquire more tokens

Treasury Burn Process
The treasury wallet receives tokens and then burns them:

import { burnTokensFromTreasury, getTreasuryBalance } from './services/solana/treasuryBurn';
// Check treasury balance
const balance = await getTreasuryBalance(treasuryPublicKey);
// Prepare burn transaction (executed by treasury via Helius DAS API)
const result = await burnTokensFromTreasury(
  treasuryPublicKey,
  100,
  true  // close account after burn
);

Database Migration
Run the migration to create the token_burns table:

psql "postgresql://neondb_owner:npg_KRTF4tIxg6wB@ep-dawn-hill-aeudhd5l.c-2.us-east-2.aws.neon.tech/neondb?sslmode=require" -f db/migrations/create_token_burns_table.sql

See DATABASE_MIGRATION_GUIDE.md for detailed instructions.

Security Considerations
Wallet Signing: All burns require user signature via wallet adapter
Balance Checks: Always verify sufficient balance before burning
Transaction Confirmation: Burns are confirmed on-chain before proceeding
Error Handling: Failed burns are logged but won't execute AI services
Admin Bypass: Admin wallet (if set) may have different rules
Monitoring & Analytics
Track Platform-Wide Burns
const allStats = await BurnTrackingService.getAllBurnStats();
console.log(`Platform Total Burned: ${allStats.total_burned} X402`);
console.log(`Total Transactions: ${allStats.total_burns}`);

View Burn Transactions
All burns are visible on Solana Explorer:

https://explorer.solana.com/tx/{transaction_signature}
Troubleshooting
Common Issues
"Insufficient balance"

User doesn't have enough X402 tokens
Show current balance and required amount
"Transaction failed"

Network congestion or RPC issues
Retry after a few seconds
Check Helius API status
"Wallet not connected"

Ensure wallet adapter is properly initialized
User must connect wallet first
"Failed to confirm transaction"

Transaction may still be processing
Check transaction signature on Solana Explorer
Debug Mode
Enable detailed logging:

// Burns include detailed console logs
console.log(`🔥 Burning ${amount} X402 tokens...`);
console.log(`✅ Token Account: ${account.toString()}`);
console.log(`✅ Transaction sent: ${txid}`);

Testing
Test Flow
Connect a test wallet with X402 tokens
Try small burn (10 X402)
Verify transaction on Solana Explorer
Check database for burn record
Verify balance decreased
Test Accounts
Use Solana devnet for testing:

Get devnet SOL from faucet
Mint test X402 tokens
Test all payment flows
Future Enhancements
Potential improvements:

Batch burning for multiple operations
Burn discounts for volume users
Token staking for reduced fees
Burn analytics dashboard
Automatic price adjustments based on token value
Support
For issues:

Check browser console for errors
Verify Helius API configuration
Confirm wallet has SOL for gas fees
Check database migration status
Review Solana transaction signatures
