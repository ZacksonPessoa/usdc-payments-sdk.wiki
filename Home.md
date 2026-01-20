<!-- PAGE: Configuration -->

# Configuration

The USDC Payments SDK is designed to work out-of-the-box with sensible defaults, but it requires specific configuration for network selection and server-side verification.

## Network Configuration

The SDK supports two environments: **TESTNET** (for development) and **PUBLIC** (Mainnet).

### Client-Side (React)

When using the `PayWithUSDC` component, you can specify the network via the `network` prop.

```javascript
// Default is "TESTNET"
<PayWithUSDC network="TESTNET" ... />

// For Production
// "PUBLIC" refers to the Stellar Public Network (Mainnet)
<PayWithUSDC network="PUBLIC" ... />
```

### Server-Side (Node.js)

The `PaymentMonitor` must be configured to watch the same network as your client.

```javascript
import { PaymentMonitor } from "@zacksonpessoa/usdc-payments-sdk/server";

// Development
const monitor = new PaymentMonitor("TESTNET", ...);

// Production (Mainnet)
const monitor = new PaymentMonitor("PUBLIC", ...);
```

## Server Verification Configuration

To receive secure payment confirmations, you must configure the `PaymentMonitor` with your webhook endpoint details.

```javascript
const monitor = new PaymentMonitor(
  "TESTNET",
  "YOUR_MERCHANT_PUBLIC_KEY",
  {
    // The URL where the SDK will send POST requests
    url: "https://api.yourdomain.com/webhooks/payment",

    // A strong secret key used to sign the webhook payload (HMAC-SHA256)
    secret: process.env.WEBHOOK_SECRET
  },
  {
    // Time in minutes before a pending payment expires (Default: 15)
    timeoutMinutes: 15
  }
);
```

### Environment Variables

We recommend storing sensitive values in environment variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `STELLAR_NETWORK` | The active network | `TESTNET` or `PUBLIC` |
| `MERCHANT_WALLET_ADDRESS` | Public key receiving funds | `G...` |
| `WEBHOOK_URL` | Your backend endpoint | `https://api.site.com/hook` |
| `WEBHOOK_SECRET` | Secret for signature verification | `whsec_...` |

---

<!-- PAGE: Wallet -->

# Wallet

The SDK uses a `WalletAdapter` pattern to interact with user wallets. This ensures that **private keys are never handled directly by your application logic** in the frontend, preventing security risks.

## Supported Wallets

### Freighter (Web)

The SDK includes a built-in adapter for [Freighter](https://www.freighter.app/), a non-custodial browser extension wallet.

#### Usage

```javascript
import { FreighterWallet } from "@zacksonpessoa/usdc-payments-sdk";

const wallet = new FreighterWallet();

// Check if connected (Conceptual)
const publicKey = await wallet.getPublicKey();
```

## Custom Wallets

You can integrate any Stellar-compatible wallet (e.g., Albedo, xBull, WalletConnect) by implementing the `WalletAdapter` interface.

```typescript
import { WalletAdapter, NetworkName } from "@zacksonpessoa/usdc-payments-sdk";

class MyCustomWallet implements WalletAdapter {
  async getPublicKey(): Promise<string> {
    // Return the user's public key
    return "G...";
  }

  async signAndSubmit(xdr: string, network: NetworkName): Promise<{ hash: string }> {
    // 1. Sign the XDR
    // 2. Submit to Horizon
    // 3. Return the transaction hash
    return { hash: "..." };
  }
}
```

## Mobile Wallets (React Native)

> **Status:** Planned / Coming Soon

Native mobile wallet integration (via WalletConnect or similar protocols) is scheduled for the next major release. Currently, the SDK supports web-based wallets.

---

<!-- PAGE: USDC (Trustline & Balance) -->

# USDC (Trustline & Balance)

Stellar requires accounts to establish a "Trustline" before they can hold non-native assets like USDC.

## Trustlines

> **Current Status:** The SDK v0.1.0 assumes the user's wallet (e.g., Freighter) handles trustline management.

When a user attempts to pay with USDC:
1.  **Wallet Check:** Most modern wallets (like Freighter) will automatically detect if the user needs a trustline and prompt them to add it if missing.
2.  **Manual Management:** Users can manually add the USDC trustline in their wallet settings using the official USDC Issuer address.

### Official USDC Issuer Addresses

| Network | Asset Code | Issuer Address |
|---------|------------|----------------|
| **Testnet** | USDC | `GBBD47IF6LWSO2X7B5IMCLNO5NA6MXBJPG2AL5G6YKEW5BHE67SR71N4` |
| **Mainnet** | USDC | `GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN` |

> **Warning:** The SDK does NOT auto-discover issuers. Always explicitly define the USDC issuer in your code to prevent asset spoofing.

## Checking Balances

> **Status:** High-level `getBalance()` methods are planned.

To check a user's USDC balance currently, you can use the underlying `stellar-sdk` or query the Horizon API directly.

```javascript
// Pseudocode Example using stellar-sdk
import { Horizon } from "stellar-sdk";

const server = new Horizon.Server("https://horizon-testnet.stellar.org");
const account = await server.loadAccount("USER_PUBLIC_KEY");

const usdcBalance = account.balances.find(
  (b) => b.asset_code === "USDC" && b.asset_issuer === "ISSUER_ADDRESS"
);

console.log("Balance:", usdcBalance?.balance);
```

---

<!-- PAGE: Payments (Send / Receive) -->

# Payments (Send / Receive)

The SDK separates the **Submission** (Client) from the **Confirmation** (Server) to ensure security.

## Sending Payments (Client-Side)

Use the `PayWithUSDC` component to initiate a payment. This handles the UI, wallet interaction, signing, and submission to the network.

### Key Concepts
*   **Submission != Confirmation:** When the `onSuccess` callback fires, it means the transaction was *broadcast* to the network. It does not guarantee the funds have safely arrived and been verified by your business logic.
*   **Memo:** Always provide a unique `memo` (e.g., Order ID) to track the payment.

```javascript
<PayWithUSDC
  amount={10}
  assetCode="USDC"
  destination="MERCHANT_ADDRESS"
  memo="ORDER_123" // Critical for tracking
  wallet={wallet}
/>
```

## Receiving Payments (Server-Side)

Never rely on the frontend to confirm a payment. Use the `PaymentMonitor` on your backend.

### Verification Flow
1.  **Monitor:** The server watches the blockchain for transactions matching your Merchant Address.
2.  **Match:** It looks for a transaction with the specific `Memo` (e.g., "ORDER_123").
3.  **Validate:** It strictly checks that the **Asset** is USDC, the **Issuer** is correct, and the **Amount** matches the expectation.
4.  **Confirm:** Only then does it trigger your webhook or callback.

### Monitoring Strategy
The `PaymentMonitor` currently uses **polling** on the Horizon API at regular intervals (default: 5 seconds). Support for **streaming** (Server-Sent Events) is planned for future versions to provide lower latency.

### Security Guarantees
*   **Spoofing Prevention:** Malicious clients cannot fake a payment confirmation.
*   **Amount Checking:** Prevents "partial payment" attacks (sending 0.0001 USDC instead of 100).
*   **Asset Checking:** Prevents "fake token" attacks (sending a fake "USDC" created by an attacker).

---

<!-- PAGE: Examples -->

# Examples

## Security Notes

Before implementing, please review these critical security rules:

- **Never expose private keys** in frontend code.
- **Always validate payments on the server** using `PaymentMonitor`.
- **Do not trust client-side callbacks** (`onSuccess`) as proof of payment.
- **Use HTTPS** for all webhook endpoints in production.

## Example – JavaScript (Node.js)

**Server-Side Payment Monitoring**

This script runs on your backend to verify incoming payments securely.

```javascript
import { PaymentMonitor } from "@zacksonpessoa/usdc-payments-sdk/server";

// 1. Configure the Monitor
// "TESTNET" = Development, "PUBLIC" = Mainnet
const monitor = new PaymentMonitor(
  "TESTNET", 
  "GA...MERCHANT_ADDRESS", 
  {
    url: "https://api.myshop.com/webhooks/payment",
    secret: "my_webhook_secret"
  }
);

// 2. Register an Expected Payment (Intent)
// Call this when your frontend creates an order
monitor.registerPayment("ORDER_123", {
  amount: 25.00,
  assetCode: "USDC",
  issuer: "GBBD47IF6LWSO2X7B5IMCLNO5NA6MXBJPG2AL5G6YKEW5BHE67SR71N4", // Testnet USDC
  destination: "GA...MERCHANT_ADDRESS"
});

// 3. Start Polling
monitor.start();
```

## Example – React (Web)

**Client-Side Checkout Component**

Integrate this into your checkout page.

```javascript
import React from "react";
import { PayWithUSDC, FreighterWallet } from "@zacksonpessoa/usdc-payments-sdk";

export default function CheckoutPage() {
  const wallet = new FreighterWallet();

  const handleSuccess = (txHash) => {
    console.log("Transaction Submitted:", txHash);
    // Show "Processing..." UI while waiting for server confirmation
    // DO NOT mark order as paid here.
  };

  return (
    <div className="checkout-container">
      <h1>Pay $25.00</h1>

      <PayWithUSDC
        amount={25.00}
        assetCode="USDC"
        issuer="GBBD47IF6LWSO2X7B5IMCLNO5NA6MXBJPG2AL5G6YKEW5BHE67SR71N4"
        destination="GA...MERCHANT_ADDRESS"
        memo="ORDER_123"
        wallet={wallet}
        onSuccess={handleSuccess}
        onError={(err) => alert("Payment Failed: " + err.message)}
      />
    </div>
  );
}
```

## Example – React Native (Mobile)

> **Status:** Coming Soon
>
> Native mobile components (`<PayWithUSDC.Native />`) and wallet adapters (WalletConnect) are planned for the next release.

*Pseudocode of planned API:*

```javascript
// COMING SOON - NOT AVAILABLE IN v0.1.0
import { PayWithUSDC } from "@zacksonpessoa/usdc-payments-sdk/native";

<PayWithUSDC
  amount={25}
  assetCode="USDC"
  // ... similar props
/>
```
