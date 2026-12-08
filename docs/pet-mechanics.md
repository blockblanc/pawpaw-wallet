# 🐾 Pet mechanics: care actions ↔ wallet actions

Principle: **every care action maps to a real, useful wallet action.** Nothing is a dark pattern. The pet never pushes you to buy or spend. It rewards good habits.

## The loop
| Pet need | Care action | Wallet action underneath | Frequency |
|---|---|---|---|
| 💧 Thirsty | Give water | Open the app, check balance, let it sync | daily (streak) |
| 🍖 Hungry | Feed | Receive funds: show your receive QR | weekly |
| 🎾 Bored | Play | Send a payment: pay a friend, tip, or spend at a merchant | whenever |
| 🛁 Dirty | Bath / groom | Security hygiene: verify seed backup, enable PIN or biometrics, update the app | monthly |
| 💤 Tired | Sleep | Move savings to cold storage or a "sleep" sub-wallet you don't touch | rare |
| 🚶 Restless | Walk | Go somewhere in real life: scan a QR at a meetup or a merchant | events |
| 🩺 Sick | Vet | Something is wrong: unconfirmed transaction, node unreachable, outdated app. The pet explains it in plain words | on error |

## Personality
| Moment | 🐱 Cat | 🐶 Dog |
|---|---|---|
| Transaction confirmed | miaow + slow blink | woof + tail wag |
| Syncing | purring, curled up | panting, ears up |
| Ignored 3+ days | turns its back, knocks a coin off the table | sad eyes, brings you its leash |
| Big receive | zoomies | zoomies |
| Failed send | hiss, then explains | whimper, then explains |
| Backup done | licks paw, proud | rolls over, proud |

## Growth
- Kitten / puppy → adult over the first 30 days of care. Growth is time + habits + knowledge, never money in the wallet (rich ≠ better pet).
- Cosmetics are unlocked by achievements: first backup, first send, 7-day streak, 3 meetup check-ins, conference attendance = special costume.
- No pay-to-win. Rewards are never coins.

## Tricks (features the pet "learns")
- **Sit**: reacts to confirmations. **Fetch**: pulls up your receive QR. **Shake**: shake the phone to hide balances (privacy in public).
- **Growl**: warns when a pasted address differs from the scanned one, or when a URL in a QR looks like phishing.
- **Speak**: reads a transaction aloud in plain words ("you sent 0.1 XMR to Sam, fee was 2 cents, confirmed in 4 minutes").

## Health ring = security score
A ring around the pet, 0–100, shown as fur shininess. It fills with: backup verified · PIN or biometrics · app updated · own node or Tor · duress PIN set · no address reuse (Bitcoin). Dull fur = low score. Shiny fur = high. **Balance never counts.** Tap the ring and the pet tells you the one thing to fix.

## Sound and haptics
- Every sound has a mute toggle and respects the phone's silent switch.
- Haptic "purr" on long sync. Short double tap on confirmation.

## Art direction
- Super kawaii: big eyes, round shapes, pastel palette, soft shadows. Tamagotchi meets Neko Atsume meets a modern wallet.
- Two full skins (cat, dog) with a shared layout, so the codebase has one UI tree and two themes.

## Ethics guardrails
- Pet mood never depends on balance or on spending.
- No notifications more than once a day unless the user opts in.
- Anything that involves buying shows fees up front and is opt-in.
- No background sync on iOS: hunger and thirst are computed from timestamps when the app opens, not from live chain state. No push server that would hold addresses.
