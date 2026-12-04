# 💊 ChainTrace X
### Blockchain-Based Pharmaceutical Supply Chain Traceability & Smart Recall Management System

> 🔐 Trust Every Medicine. Trace Every Journey.

ChainTrace X is a blockchain-powered pharmaceutical supply chain management platform designed to improve medicine authenticity, transparency, traceability, and recall management. It helps authorized stakeholders track medicine batches from manufacturers to pharmacies while allowing customers to verify product details through QR codes.

## 🌍 Problem Statement
Counterfeit medicines, unauthorized distribution, poor supply-chain visibility, and delayed product recalls create serious public-health risks. Traditional systems often lack transparent, tamper-resistant records of medicine movement.

## 💡 Our Solution
ChainTrace X combines blockchain technology, QR-based verification, role-based access control, and supply-chain monitoring to provide a transparent medicine tracking ecosystem.

## ✨ Key Features
- 🔗 Blockchain-based medicine batch registration
- 🏭 Manufacturer authorization and batch management
- 📦 Distributor and warehouse custody tracking
- 🏥 Pharmacy batch verification and inventory tracking
- 📱 QR-based medicine authenticity verification
- 🚨 Smart medicine recall management
- 🌡️ Cold-chain temperature and humidity monitoring (simulator / optional IoT)
- 📄 Document integrity verification using SHA-256 hashes
- 📊 Analytics, reports, and audit logs
- 🔐 Secure authentication and role-based access control

## 👥 User Roles
1. 🛡️ Super Admin / Regulatory Admin
2. 🏭 Manufacturer
3. 🚚 Distributor
4. 🏢 Warehouse Manager
5. 🏥 Pharmacy / Retailer
6. 👤 Customer / Public User

## 🔄 How It Works
1. Manufacturer registers a medicine batch.
2. A unique QR identity is generated for the batch.
3. Authorized distributors and warehouses record custody transfers.
4. Pharmacies receive and verify the medicine batch.
5. Customers scan the QR code to view registered product details and status.
6. Admin can recall a batch, and its verification status displays a recall warning.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Database | MongoDB, Mongoose |
| Blockchain | Solidity, Hardhat, Ethereum |
| Web3 | Ethers.js |
| Security | JWT, bcrypt |
| QR Verification | QR Code Generation & Scanning |
| Document Integrity | SHA-256, IPFS (planned/integration-dependent) |
| Visualization | Recharts, Three.js |

## 🏗️ Project Structure
```
ChainTrace-X/
├── frontend/
├── backend/
├── blockchain/
│   ├── contracts/
│   ├── scripts/
│   └── test/
├── uploads/
├── docs/
├── .env.example
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites
- Node.js and npm
- MongoDB
- Git
- A supported browser

### 1. Clone the Repository
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd ChainTrace-X
```

### 2. Install Dependencies
Install dependencies separately inside the frontend, backend, and blockchain folders once their package files are available.

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and configure the database connection, JWT secret, blockchain RPC URL, and contract settings.

### 4. Start the Application
Use the run commands documented in the frontend, backend, and blockchain folders.

> ⚠️ Setup commands may change as development progresses. Follow the latest project documentation.

## 🔒 Security & Reliability
- Role-based authorization
- Password hashing
- Protected API endpoints
- Duplicate batch prevention in the smart contract
- Authorized custody transfers
- Recall and expiry restrictions
- Blockchain event records and audit logs

## 🎯 Expected Impact
- 🛡️ Helps customers verify registered medicine batch information.
- 🔍 Improves supply-chain transparency.
- 🚨 Supports faster recall communication.
- 📦 Improves accountability across authorized stakeholders.
- 🌍 Contributes to safer pharmaceutical distribution.

## 🧪 Development Status
🚧 **Currently under development**

The initial blockchain foundation includes smart-contract rules, deployment scripts, database model definitions, and planned contract tests. The complete backend, frontend, integrations, and end-to-end testing are being developed.

**Note:** Blockchain records provide tamper-resistant transaction history; they do not independently prove that a physical medicine package is genuine. Authenticity depends on trusted registration, secure product identity, and authorized supply-chain participants. Sensor simulation must be distinguished from real IoT readings.

## 🚀 Future Enhancements
- 📡 Real-time ESP32 sensor integration
- 🌐 Public blockchain testnet deployment
- 📲 Mobile application
- 🔔 Automated recall notifications
- 📈 Advanced supply-chain analytics
- 🏛️ Integration with authorized pharmaceutical systems

## 👩‍💻 Academic Project
Developed as a B.Tech Information Technology project to explore blockchain-based pharmaceutical traceability and product recall management.

## ⭐ Support
If you find this project interesting, give the repository a ⭐ on GitHub!

---
**💊 ChainTrace X — Trust Every Medicine. Trace Every Journey.**
