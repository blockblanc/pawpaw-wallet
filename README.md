# 🐾 PawPaw Wallet

**A self-custody wallet that is also a pet.** On first launch you pick a cat or a dog. From then on, every care action is a security action. Feeding is receiving. Grooming is checking your backup. The pet growls when a pasted address does not match the one you scanned. It gets shiny when your security score is high. It is happy you are back, never angry that you left.

PawPaw is built for people who have never held their own money online and are a little scared of it. The goal is simple: make self-custody and privacy the *friendlier* option, not the braver one.

> Status: **design complete, clickable prototype, code not started.** See [Roadmap](#roadmap). Made by [CryptoCanal](https://cryptocanal.org), Amsterdam.

> ⚠️ **Not for real money yet.** Everything here is a design and a UX prototype. The first builds will be early alpha, for testers only, with Garden play money and testnet. No release holds real funds until all key-handling code has had a human security review and an independent audit (see [Roadmap](#roadmap)).

## Why

Self-custody wallets lose most newcomers in the first week. The seed phrase is scary, nothing happens after setup, and the app is forgotten. Custodial apps win by being friendly, at the price of surveillance and of someone else holding your money.

Habit-loop apps know how to bring people back every day. They mostly use that power to make people spend. PawPaw uses it to make people **keep their keys safe**.

- A habit loop (come back to care for the pet) solves the number one problem of self-custody wallets: people forget them.
- "Hygiene" actions (backup, verify seed, update) become pet care, so security stops being a chore.
- Community events become in-app moments, and the app becomes the community's membership card.

## Five rules before any feature

1. **Kind, never guilt.** The pet is just happy you're back. A lost streak is "welcome home", not "you failed".
2. **Local-first.** Progress, streaks and badges live on the phone. No account, no server, no leaderboard that knows your addresses.
3. **Cosmetics only.** Rewards are costumes, collar tags, tricks, sounds. Never coins.
4. **Every reward is earned by a real skill or a real safety action.** Mood never depends on balance or on spending.
5. **Skip allowed.** Experts take a placement test and jump straight to the adult pet. Nobody is forced through "what is a seed phrase".

## How it works

| Pet need | Care action | What really happens | Frequency |
|---|---|---|---|
| 💧 Thirsty | Give water | Open the app, let it sync | daily (streak) |
| 🍖 Hungry | Feed | Receive funds: show your receive QR | weekly |
| 🎾 Bored | Play | Send a payment to a friend or a merchant | whenever |
| 🛁 Dirty | Bath | Security hygiene: verify backup, set PIN, update | monthly |
| 💤 Tired | Sleep | Move savings to a cold "sleep" wallet | rare |
| 🚶 Restless | Walk | Scan a QR at a meetup or a merchant | events |
| 🩺 Sick | Vet | Something is wrong; the pet explains it in plain words | on error |

Three layers, one progress bar (the pet's growth stage). Details in [docs/](docs/):

| Layer | Borrowed from | Job | Doc |
|---|---|---|---|
| 🐾 Care loop | Tamagotchi | daily habit: open, check, back up | [pet-mechanics.md](docs/pet-mechanics.md) |
| 🎓 Paw School | Duolingo | learn self-custody and privacy in 2-minute bites, each ending in a real action | [gamification.md](docs/gamification.md) |
| 🎪 Playground | Pokémon Go, Neko Atsume | people and places: meetups, friends' pets, collar tags | [gamification.md](docs/gamification.md) · [social.md](docs/social.md) |

The pet grows from 🥚 egg (backup verified = hatch) to 🐣 kitten/puppy, 🐈 street smart, 🥷 ninja (privacy: own node, Tor) and 🛡️ guardian (cold storage, inheritance). Growth is time + habits + knowledge, never money.

**The Garden** is a sandbox with play money. Newcomers send, receive and mess up before anything is real.

Four more design pieces:

- 🥚 **Onboarding**: cat or dog, then two playful questions (night owl or 5am club, where your pet lives). Every question sets something real, nothing leaves the phone. [onboarding.md](docs/onboarding.md)
- 🏡 **The pet's world**: a small canal town where each wallet feature is a place and every object in the pet's home is a memory of something you did. Nothing is bought. [world.md](docs/world.md)
- 🦮 **Unleashed**: an opt-in agent mode. The pet gets pocket money in its own pouch and acts alone inside limits written in plain code: your approved list only, no trading, one tap to call it back, a diary of every action. Later phase, after legal and security review. [unleashed.md](docs/unleashed.md)
- 🥷 **Shadow mode**: when a payment is private, the pet wears a cap and a mask. Always on for privacy coins, a switch for others, and never a mask that is not true. [shadow-mode.md](docs/shadow-mode.md)

## Prototype

Open [prototype/index.html](prototype/index.html) in a browser (phone or desktop). It walks through onboarding (pick a pet, two playful questions, hatch it by backing it up), the home with the care loop, health ring and memory objects, a Paw School lesson, the Garden (with Shadow mode on Monero, Solana and Bitcoin), and the Leash tab (the pet as an agent with pocket money, play money only). No real keys, no network, demo words only. The pictures are the current art direction: a hand-drawn anime look, a black and white kitten and a caramel puppy in Amsterdam, with a houseboat, a canal house or a thatched Dutch farm as their home. The two pets on the first screen are animated: the kitten grooms its paw, the puppy wags its tail.

## Tech

- Fork of [Cake Wallet](https://github.com/cake-tech/cake_wallet) (Flutter, MIT): one codebase for Android and iOS, Monero first-class, Bitcoin, own-node support, no login server. [Why Cake](docs/why-fork-cake.md).
- The pet layer is a separate package over Cake's screens, rebased on upstream monthly.
- Pet engine runs offline and deterministic: hunger and thirst are computed from timestamps when the app opens. No push server, no analytics.
- Coins: everything Cake Wallet supports, plus Zcash, Zano and Dash. Privacy coins first.
- Reproducible builds and an F-Droid release are part of the roadmap.

## What we refuse

Guilt notifications and "your pet is dying" timers · paid streak freezes, loot boxes, gacha · mood or growth tied to balance, deposits or trading · leaderboards or friends lists that leak addresses or balances · rewards in coins or tokens · more than one notification a day unless you opt in.

## Roadmap

| Phase | What | Status |
|---|---|---|
| 0 | Design: pet mechanics, gamification, social, onboarding, world, agent mode, fork choice | ✅ |
| 1 | Clickable prototype | ✅ ([prototype](prototype/index.html)) |
| 2 | MVP: fork, rebrand, egg → kitten onboarding, care loop, health ring, 5 lessons, streak, 3 cosmetics | ⬜ |
| 3 | Alpha with meetup attendees in Amsterdam, Rotterdam, Zürich and Portsmouth NH (Garden and testnet only); event check-in | ⬜ |
| 4 | Garden sandbox, Ninja path, Sniff (offline pet meet), home-screen widget | ⬜ |
| 5 | **Security review and independent audit** of the fork delta and all key, seed, signing and network code; reproducible builds. Nothing holds real funds before this | ⬜ |
| 6 | Public release: F-Droid, Android, then iOS | ⬜ |

How we will know it works: % of users with a **verified backup at day 7** · day-7 and day-30 return rate · lessons completed · health-ring average · event check-ins.

## How it is built

Product, mechanics, lessons and ethics rules are written by a human. Implementation is AI-assisted under human direction. Every line that touches keys, seeds, signing, networking or the Cake upstream merge is reviewed by an experienced Flutter / Monero developer, and the fork delta is audited before any release holds real funds. We say this openly because wallet code nobody reviews is how people lose money.

## Contributing

Issues and pull requests are welcome, especially from people who have onboarded a scared friend. Design discussions happen in the issues. Art, sound, Flutter and **security review** help wanted.

## Licence

MIT, see [LICENSE](LICENSE). Cake Wallet is MIT; its notices are kept. "Cake Wallet" and "Monero.com" are trademarks of their owners and are not used in PawPaw builds.
