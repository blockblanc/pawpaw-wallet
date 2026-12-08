# 🍰 Why PawPaw forks Cake Wallet

Research date: September 2026. Sources linked. Anything marked *unverified* needs a second look.

## The choice
1. **MIT licence, no strings.** Fork, rename, ship. ([LICENSE](https://raw.githubusercontent.com/cake-tech/cake_wallet/main/LICENSE.md))
2. **Pure seed-based self-custody.** No account or login server to run. Edge's login/2FA/recovery server is closed-source and needs an Edge-issued key, so a public Edge fork never fully owns its account layer.
3. **Monero is first-class**, with your-own-node support. A privacy-first crowd will demand that.
4. One Flutter codebase for iOS + Android, Docker builds for Android, and proven variants: Monero.com is a build flavour of the same repo, and the Zano team maintains a third-party fork.

**The catch:** Cake's UI is a big Material 3 app. A kawaii skin means touching many screens, not just swapping colour tokens. Plan: a thin "pet shell" over Cake's screens, the pet layer as a separate package, rebase on upstream monthly. A Mac is needed for iOS builds.

## Side by side
| | 🍰 Cake Wallet | 🌐 Edge Wallet |
|---|---|---|
| Stack | Flutter / Dart, one codebase | React Native + TypeScript; core runs in a WebView |
| Licence | MIT | GUI BSD-3; **core: custom clause, modified source needs written permission** ([source](https://github.com/EdgeApp/edge-core-js/blob/master/LICENSE)) |
| Coins | XMR, BTC, ETH, LTC, BCH, POL, BASE, ARB, SOL, TRX, XNO, ZANO, DCR, WOW; Bitcoin Silent Payments; self-custodial Lightning since Mar 2026 | Many chains; Monero via `react-native-monero` since v4.49 (Jul 2026) |
| Theming | Material 3 tokens + MobX theme store; fonts/images/animations not centralised ([themes README](https://raw.githubusercontent.com/cake-tech/cake_wallet/main/lib/themes/README.md)) | Config-driven rebrand, easier to re-skin |
| Servers you depend on | All optional: price API, default nodes (custom allowed), swap partners ([nodes doc](https://docs.cakewallet.com/features/managing-your-wallet/manage-nodes)) | Sync server open source; **login server closed**; API key by request |
| Build | Android: Docker image, ~9 min. iOS: pinned macOS/Xcode/Flutter versions ([docs](https://github.com/cake-tech/cake_wallet/tree/main/docs/builds)) | Standard RN: npm, CocoaPods, Gradle, Firebase config |
| Forks | Monero.com variant; Zano fork ([repo](https://github.com/hyle-team/zano_cake_wallet)) | Hobby forks only |
| MVP effort, 2 devs | **~10–14 weeks** | ~12–18 weeks **plus** a gating dependency on permission and an API key |

## Other options (short)
- **Stack Wallet** (Cypher Stack): Flutter, ~25 coins incl. XMR/BTC, but **GPL-3**, so the fork must be GPL-3 too.
- **Unstoppable Wallet**: MIT, native Monero since Aug 2025, but two native apps (Kotlin + Swift) = double the re-skin work.
- **BlueWallet** (BTC only) · **Zashi** (Zcash only) · **Feather** (desktop) · **Monerujo** (Android only). None fit a cross-platform multi-coin pet.

## Risks to design around
- **Apple rules:** wallet apps must ship from an *organisation* developer account (3.1.5(i)); **no crypto rewards for completing tasks** (3.1.5(v)). Pet rewards stay cosmetic. ([guidelines](https://developer.apple.com/app-store/review/guidelines/))
- **Google Play:** non-custodial wallets are fine but need the Financial Features declaration. ([policy](https://support.google.com/googleplay/android-developer/answer/16329703))
- **No background sync on iOS:** compute pet hunger/thirst from timestamps when the app opens. No push servers that would hold addresses.
- **Monero sync on mobile is slow** on a full node; a light-wallet server is faster but learns your view key. Give users the choice, explain it in pet language.
- **Upstream drift:** Cake ships roughly monthly. Keep the pet layer separate; never edit upstream screens you don't have to.
- **Animations and sound:** Rive or Lottie work in Flutter; watch battery on idle animations. Every sound gets a mute toggle.

## Licensing to-do for the public fork
- Keep the MIT copyright + permission notice. "Cake Wallet" and "Monero.com" names and logos are trademarks: rename, re-logo, remove Cake links.
- Bundle notices for monero_c / monero (BSD-3). Flutter's LicensePage collects pub dependencies automatically.

## Precedents (nobody has done this well yet)
- **WalletPet** (2018): a cat that reacted to portfolio moves. Last update March 2019. Dead.
- **Frenpet** (2023): Tamagotchi NFT game, not a wallet. **Tamayoshi** (2024): hackathon prototype. **Aavegotchi**: DeFi game. **ByPet** (2026): faucet-style custodial rewards, the model Apple bans.
- Takeaway: a maintained, self-custodial, Monero-capable pet wallet does not exist. The closest attempt died within a year because it was a portfolio toy, not a habit loop.
