# milestone-logistics: Usage, testing, troubleshooting and recovery

Register one shipper and one carrier with different test wallets. From shipper create a small local test agreement (positive duration <=90 days, 1–10 milestones, 1–10 checkpoints each, ascending deadlines, payout percentages total 100). Confirm full funding with fake ETH. Connect carrier; request a checkpoint. Switch shipper; approve it. Verify milestone payout and transaction history. Test termination/refund on a separate agreement; never use real funds.

Root:
```powershell
npx hardhat test solidity
npx hardhat test
npx tsc --noEmit
```
Frontend:
```powershell
npm run lint
npm run build
```
| Failure | Action |
|---|---|
| No compiled artifact | Run npx hardhat build at root; verify ABI and deployment address mapping |
| Wrong network/account | Match Ganache RPC/chain ID and wallet |
| Revert on deployment | Check London EVM compatibility and contract wiring |
| Stale reconciliation | Inspect deployment record; use --reset only for an explicitly disposable local deployment |
| Insufficient funds | Use funded test wallet; verify payout and gas |

Sepolia is configured with chain ID 11155111; use authorized testnet-only keys via Hardhat keystore variables SEPOLIA_RPC_URL and SEPOLIA_PRIVATE_KEY. Deploy only with owner consent; build frontend against matching deployment. Vercel can publish frontend/dist after npm run build; validate wallet/network; no production deployment recommended. Backup local Ganache workspace and Ignition address records, preserve encrypted keystore and recovery information securely, never commit private keys. Recreating local chain requires redeployment and wallet reconnection.

---
Source reviewed: `f01927ae5289` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
