![Verity Network](verity-logo.png)

# Verity Network Explorer

**Real-time blockchain visualization for the fastest privacy-focused network**

A beautiful, responsive block explorer for Verity Network featuring live block production monitoring, transaction tracking, and privacy-focused design.

## 🌐 Live Demo

**[explorer.veritynetwork.io](https://explorer.veritynetwork.io)**

## ✨ Features

- 🔄 **Real-time Updates** - Live block production every 5 seconds
- 🎨 **Beautiful UI** - Gradient design matching Verity branding
- 🔒 **Privacy Indicators** - Shows shielded transaction badges
- 📊 **Network Stats** - Block height, validators, transaction counts
- 🔍 **Transaction Search** - Search by block height or transaction hash
- 📱 **Mobile Responsive** - Works perfectly on all devices
- ⚡ **Fast Performance** - Lightweight and optimized

## 🎯 What It Shows

### Network Information
- Current block height
- Block production time (5 seconds)
- Active validators
- Chain ID
- Total transactions

### Block Details
- Block number and timestamp
- Transaction count (with privacy badges)
- Block hash
- Shielded transaction indicators

### Transaction Details
- Transaction hash
- Block inclusion height
- Confirmation status
- Privacy status (all transactions are fully shielded)
- **Note**: Sender, receiver, and amounts are hidden (privacy feature)

## 🚀 Quick Start

### View Locally
```bash
# Clone the repository
git clone https://github.com/Ksavu/verity-explorer.git
cd verity-explorer

# Serve locally
python3 -m http.server 8000

# Open http://localhost:8000
```

### Deploy to Netlify

1. Fork this repository
2. Connect to Netlify
3. Deploy from `main` branch
4. Done! ✅

### Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## 🎨 Design

The explorer features:
- **Dark theme** optimized for readability
- **Gradient accents** (cyan to yellow) matching Verity branding
- **Glassmorphism effects** for modern aesthetics
- **Smooth animations** for enhanced UX
- **Privacy badges** to highlight shielded transactions

## 🔧 Configuration

To connect to your own Verity Network node:

1. Edit `index.html`
2. Update the RPC URL:
```javascript
   const RPC_URL = 'http://YOUR_NODE_IP:26657';
```
3. Or use ngrok/cloudflare tunnel for remote access

## 📊 Architecture
```
verity-explorer/
├── index.html          # Main explorer page
├── verity-icon.png     # Verity icon logo
├── verity-logo.png     # Verity text logo
├── verity-favicon.ico  # Browser favicon
└── README.md           # This file
```

## 🔗 Ecosystem

- **Blockchain**: [github.com/Ksavu/verity-blockchain](https://github.com/Ksavu/verity-blockchain)
- **DEX**: [verityswap.netlify.app](https://verityswap.netlify.app)
- **Wallet**: [verity-wallet-pwa.vercel.app](https://verity-wallet-pwa.vercel.app)
- **Website**: [veritynetwork.io](https://veritynetwork.io)

## 🛡️ Privacy Features

The explorer respects Verity Network's privacy guarantees:
- ✅ Shows that transactions exist
- ✅ Shows transaction hashes and block inclusion
- ❌ Does NOT show sender addresses
- ❌ Does NOT show receiver addresses
- ❌ Does NOT show transaction amounts

This is by design - Verity Network provides complete transaction privacy through zk-SNARKs.

## 🎯 Browser Support

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Screenshots

### Desktop View
Beautiful gradient design with real-time block updates

### Mobile View
Fully responsive interface optimized for phones and tablets

## 🤝 Contributing

Contributions welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## 📄 License

MIT License - See LICENSE file for details

## 🌟 Acknowledgments

Built for Verity Network - The fastest privacy-focused blockchain

- Block Time: 5 seconds
- Privacy: Full zk-SNARK shielding
- Throughput: High-performance
- DEX: Built-in decentralized exchange

---

**Built for privacy. Optimized for speed.** 🚀
