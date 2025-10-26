# 🎫 Event Micropayments Network  
**Gasless, Real-Time, Multi-Chain Event Management Platform Powered by Yellow SDK**

The **Event Micropayments Network (EMN)** is a decentralized event management platform that enables **instant, gasless crypto payments** between attendees and vendors at live events — from music festivals to tech conferences — using **Yellow SDK** and the **ERC-7824 (Nitrolite) protocol**.

Attendees can pay with a single QR scan, vendors receive instant balances, and event organizers gain full analytics and settlement transparency — all with **zero per-transaction gas fees**.

---

## 🚀 Key Features

- ⚡ **Gasless Micropayments:** Real-time, instant off-chain payments using **Yellow SDK + ERC-7824/Nitrolite**.  
- 💸 **Vendor Dashboard:** Live sales, revenue breakdowns, refunds, and loyalty tracking.  
- 🌐 **Multi-Chain Support:** Seamlessly supports payments on Ethereum, Polygon, Arbitrum, Base, and other EVM-compatible networks.  
- 📊 **Envio HyperIndex Integration:** Indexes on-chain and off-chain events for instant analytics across multiple L2s.  
- 🔄 **HyperSync Data Layer:** Lightning-fast backfill and historical queries for purchase histories and event statistics.  
- 💰 **Loyalty & Rewards:** Attendees earn tokenized points (POAPs or NFTs) redeemable across events.  
- 🏦 **Instant Vendor Liquidity (optional):** Vendors can access instant stablecoin payouts while the main settlement finalizes.  
- 🧩 **Sponsor & Promo Engine:** Real-time offers, dynamic discounts, and campaign analytics for brand partners.  
- 🔐 **Privacy-Enhanced Receipts:** Optional ZK receipts for proof-of-spend without revealing transaction details.  

---

## 🧠 How It Works

### 1. Yellow SDK State Channels  
Each attendee–vendor pair opens an **off-chain payment channel** using Yellow SDK’s implementation of **ERC-7824**.  
- Scanning a vendor’s QR code triggers a payment within the state channel.  
- Payments are cryptographically signed off-chain and instantly reflected in the vendor’s balance.  
- The final net settlement is written on-chain only once at the end of the event.

### 2. Envio HyperIndex & HyperSync  
- **HyperIndex** indexes all `Payment`, `Refund`, and `Loyalty` events from contracts across multiple L2s.  
- **HyperSync** ensures near-instant access to both **live** and **historical** data.  
- A GraphQL API (via Hasura) exposes queries for dashboards, analytics, and community transparency.

### 3. Event Organizers Dashboard  
Organizers get a live control panel with:
- Real-time vendor analytics (sales, revenue, refunds)  
- Heatmaps and transaction volume tracking  
- Sponsor engagement insights  
- Multi-chain reconciliation reports

---

## 🧩 Tech Stack

| Layer | Technology | Description |
|-------|-------------|-------------|
| **Off-Chain Payments** | [Yellow SDK](https://yellow.com) | Enables ERC-7824 state channels for instant, gasless transactions |
| **Smart Contracts** | Solidity + ERC-7824 | Payment, Refund, and Loyalty contracts |
| **Data Indexing** | [Envio HyperIndex](https://docs.envio.dev/docs/HyperIndex/overview) | Multichain event indexing & real-time analytics |
| **Historical Sync** | [Envio HyperSync](https://docs.envio.dev/docs/HyperSync/overview) | Parallel blockchain data pipeline for historical queries |
| **Frontend** | React + Tailwind CSS + TypeScript | Event organizer and vendor dashboards |
| **Storage** | IPFS / Filecoin | Off-chain receipts, media, and metadata |
| **Backend** | Node.js + Express + Hasura GraphQL | API gateway, auth, and analytics layer |
| **Database** | PostgreSQL | Structured event data storage |

---

## ⚙️ Installation & Local Setup

```bash
# Clone the repository
git clone https://github.com/<your-username>/event-micropayments-network.git
cd event-micropayments-network

# Install dependencies
npm install   # or pnpm install

# Configure environment
cp .env.example .env
# Set up API keys for Envio, Yellow SDK, and RPC URLs

# Run development server
npm run dev
