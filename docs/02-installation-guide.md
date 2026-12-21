# milestone-logistics: Windows installation and configuration

## Get the repository

Open PowerShell in a parent folder of your choice. If the repository is private, use an authorized GitHub sign-in. For an existing clone, open that folder instead.

```powershell
git clone https://github.com/MhmdMahir/milestone-logistics.git
cd milestone-logistics
git switch main
```

Install Git, [Node.js](https://nodejs.org/) 22.12+ (use a supported even release compatible with Hardhat 3), archived [Ganache](https://archive.trufflesuite.com/ganache/) for local tests, and [MetaMask](https://metamask.io/). Root lock pins Hardhat 3.15.0, ethers 6.17.0 and TypeScript 6.0.3; frontend pins Vite 8.2.0, React 19.2.8; Solidity compiler is exactly 0.8.34 targeting London EVM.

In root PowerShell:
```powershell
node -v
npm -v
npm ci
cd frontend
npm ci
cd ..
```
Launch Ganache local workspace RPC http://127.0.0.1:7545 chain ID 1337. Configure MetaMask to the same network and use two different funded test wallets. Never import a real wallet private key into this setup.
```powershell
npx hardhat keystore set GANACHE_PRIVATE_KEY
npx hardhat build
npx hardhat ignition deploy ignition/modules/Logistics.ts --network ganache
cd frontend
npm run dev
```
Use the prompt to enter the Ganache-only key, not a command argument. Confirm deploy and keep the node running. Open Vite's printed URL, usually http://localhost:5173. Connect MetaMask and register. The deployed addresses must correspond to the active chain. Read [existing setup](../SETUP.md) for Counter demo and other modules.

---
Source reviewed: `f01927ae5289` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
