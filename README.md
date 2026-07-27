# Voting System 🗳️

A comprehensive blockchain-based voting system built during a summer internship project. This system combines modern web technologies with smart contracts to create a secure, transparent, and decentralized voting platform.

## 📋 Overview

This project implements a complete voting system with the following components:

- **Blockchain Smart Contracts**: Solidity-based voting contract deployed on Ethereum-compatible networks
- **Backend API**: Flask-based REST API for user management, authentication, and voting operations
- **Frontend Interface**: Bootstrap-based web UI with real-time polling results visualization
- **Database**: MySQL for user data and voting records
- **Local Development**: Ganache for local blockchain testing

## 🏗️ Project Structure

```
Voting-System/
├── Blockchain_Voting_System/
│   ├── backend/              # Flask application and smart contract integration
│   ├── sql/                  # Database schema and migrations
│   ├── needed/               # Required files for setup (Solidity, migrations, config)
│   └── README.md             # Detailed setup instructions
```

## 🛠️ Tech Stack

- **Frontend**: HTML, CSS, JavaScript, Chart.js (52.1% HTML, 3.9% JavaScript, 0.1% CSS)
- **Backend**: Python with Flask (40.9% Python)
- **Blockchain**: Solidity Smart Contracts (3% Solidity)
- **Database**: MySQL
- **Development**: Ganache (local blockchain), Truffle (contract management)

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js
- MySQL (XAMPP recommended)
- Ganache
- Truffle

### Installation Steps

1. **Start Ganache**
   ```bash
   ganache-cli
   ```
   (Default RPC: http://127.0.0.1:7545)

2. **Deploy Smart Contract**
   ```bash
   npm install -g truffle
   cd Blockchain_Voting_System
   truffle compile
   truffle migrate --network development
   ```
   ⚠️ Note: Save the deployed contract address

3. **Setup Database**
   - Start MySQL (XAMPP)
   - Import `Blockchain_Voting_System/sql/schema.sql`

4. **Setup Backend**
   ```bash
   cd Blockchain_Voting_System/backend
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Linux/Mac:
   source venv/bin/activate
   pip install -r requirements.txt
   ```

5. **Configure Environment**
   - Create `.env` file in `backend/` directory
   - Set `CONTRACT_ADDRESS` (from step 2)
   - Set `PRIVATE_KEY` (from Ganache)
   - Update `Config.py` with the same values

6. **Prepare Smart Contract Files**
   - Copy `needed/voting.sol` → `backend/contracts/voting.sol`
   - Copy `needed/2_deploy_voting.js` → `backend/migrations/2_deploy_voting.js`
   - Copy `needed/truffle-config.js` → `backend/truffle-config.js`

7. **Run the Application**
   ```bash
   python app.py
   ```
   Visit: http://127.0.0.1:5000

## 📚 Features

- ✅ User Registration & Authentication
- ✅ Admin Dashboard
- ✅ Secure Voting System with Smart Contracts
- ✅ Real-time Polling Results
- ✅ Live Result Visualization with Charts
- ✅ Blockchain Transaction Verification

## 📁 Key Files

- **Smart Contract**: `Blockchain_Voting_System/needed/voting.sol`
- **Database Schema**: `Blockchain_Voting_System/sql/schema.sql`
- **Flask App**: `Blockchain_Voting_System/backend/app.py`
- **Frontend**: `Blockchain_Voting_System/backend/templates/`
- **Configuration**: `Blockchain_Voting_System/backend/.env.example`

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the `backend/` directory:

```
CONTRACT_ADDRESS=0x...
PRIVATE_KEY=0x...
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=
MYSQL_DB=voting_db
FLASK_ENV=development
```

Refer to `backend/.env.example` for all required variables.

## 📝 Database Schema

The MySQL database includes tables for:
- User registration and authentication
- Voting records
- Poll questions and options
- Vote counts and results

See `sql/schema.sql` for detailed schema definition.

## 🌐 API Endpoints

The Flask backend provides endpoints for:
- User registration and login
- Voting operations
- Results retrieval
- Admin functions

## 💡 Development Notes

- This is a learning project built during a summer internship
- The system uses local Ganache for blockchain operations
- All smart contracts are tested and deployed locally
- Frontend uses Bootstrap for responsive design

## 📄 License

Not specified. See LICENSE file if available.

## 👥 Contributors

- DEV2111moi

## 📞 Support

For setup issues, refer to the detailed guide in `Blockchain_Voting_System/README.md`

---

**Project Status**: Summer 2025 Internship Project ✅
