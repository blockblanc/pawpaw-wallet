# 🥷 Shadow mode

When a payment is private, the pet puts on a cap and a mask, like a small masked hero. That is Shadow mode.

## The one rule
**The pet never wears a mask that is not true.** The mask shows exactly how private this payment is, and the pet says in plain words what is hidden and what is not. A mask that hides less than people think is worse than no mask.

| Pet | Meaning | Coins |
|---|---|---|
| 🥷 cap and mask, always | the coin is private by default, the user does nothing | Monero, Wownero, Zano, Zcash (shielded addresses only) |
| 🎭 mask you put on | optional privacy, switched on per payment | Solana, Ethereum, Litecoin (MWEB), Dash (while mixing) |
| 🐱 no mask | public by design; the pet says so | Bitcoin, Bitcoin Cash, Dogecoin, Tron, Nano, Decred |

## How it feels
- The pet finds its mask in Paw School, at the Ninja stage. The lesson comes first.
- Tap the mask before a send: the screen goes to night colours and the payment takes the private route.
- Waiting becomes a pet moment: while the proof is made, the pet is changing behind the curtain.
- No reward for using it. Mood and growth never depend on it.

## Coins
PawPaw plans to carry every coin Cake Wallet supports, plus Zcash, Zano and Dash. Zcash and Zano are already in Cake's code. Dash is not, so it is new wallet code, written and audited by us.

## Optional privacy: plan and honest limits
| Chain | Route | What it hides today | State |
|---|---|---|---|
| Solana | [Helius Privacy Rings](https://www.helius.dev/docs/privacy/security) | asset and amount; sender and receiver stay public until anonymous rings ship | on mainnet since Nov 2026, SDKs in alpha. Needs a Helius endpoint |
| Ethereum | [RAILGUN](https://docs.railgun.org/) | sender, receiver, amount and token inside the shielded pool | SDK is TypeScript; no Flutter binding, no maintained phone prover. About one hour of waiting after shielding. App-store acceptance is an open question |
| Litecoin | MWEB (in Cake) | amounts and addresses on the MWEB side | available upstream |
| Dash | CoinJoin | breaks the link between coins while mixing | to build |

Both the Solana and the Ethereum routes are being explored in parallel. Neither is promised until it runs on a phone, passes review and audit, and is accepted by the app stores.

## Open questions
- Can RAILGUN proofs be made on a phone inside a Flutter app, fast enough?
- Will Apple and Google accept a wallet with a shielded-pool feature?
- Can the Solana route work without a single company's endpoint?

Help and corrections welcome in the issues.
