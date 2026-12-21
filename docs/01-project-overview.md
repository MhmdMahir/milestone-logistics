# milestone-logistics: Project overview and architecture

The coursework platform lets registered shippers create milestone agreements and lock native test ETH in escrow. A carrier requests checkpoints; the shipper approves them. Completing a milestone releases its payout, while termination/deadline failure refunds remaining escrow. Previously released funds remain released.

Browser React/ethers → MetaMask signer → LogisticsClient → UserRegistry + AgreementFactory → per-agreement LogisticsContract + Escrow. There is no conventional SQL database; the chain stores agreement state and transactions. ABI files and deployed addresses connect frontend to chain.

| Path | Responsibility |
|---|---|
| contracts/UserRegistry.sol | Roles and identities |
| contracts/AgreementFactory.sol | Deploys and wires agreement and escrow |
| contracts/LogisticsClient.sol | Application-facing contract calls |
| contracts/LogisticsContract.sol | Milestone/checkpoint and deadline state |
| contracts/Escrow.sol | Funds, release and refund |
| contracts/interfaces/ | Contract types/interfaces |
| ignition/modules/Logistics.ts | Deployment wiring |
| frontend/src/contracts/ | ABI/address lookup |
| frontend/src/pages/ | Wallet onboarding, agreements, checkpoints, transactions |
| test/ and contracts/*.t.sol | Integration and Solidity tests |

See [contracts documentation](../contracts/README.md) and [frontend documentation](../frontend/README.md). This is a demonstration, not an audited payment system. Caller-provided deadline timestamps and role/escrow logic must be reviewed before any real deployment.

---
Source reviewed: `f01927ae5289` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
