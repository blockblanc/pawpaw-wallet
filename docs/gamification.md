# 🎮 Gamification: Tamagotchi × Duolingo × Playground

Companion to [pet-mechanics.md](pet-mechanics.md) (the care loop). This is the *motivation* layer: why someone opens PawPaw every day and ends up a competent, private self-custody user without noticing.

## Five rules before any feature
1. **Kind, never guilt.** Duolingo's owl shames you. PawPaw's pet is just happy you're back. Streak lost = "welcome home", not "you failed".
2. **Local-first.** XP, streaks, badges live on the phone. No account, no server, no leaderboard that knows your addresses. Social only opt-in and in person.
3. **Cosmetics only.** Rewards are costumes, collar tags, tricks, sounds. Never coins. (Also an app-store rule.)
4. **Every reward is earned by a real skill or a real safety action.** Mood never depends on balance or on spending.
5. **Skip allowed.** Experts take a placement test and jump straight to the adult pet. Nobody is forced to sit through "what is a seed phrase".

## Three layers
| Layer | Borrowed from | Job |
|---|---|---|
| 🐾 **Care loop** | Tamagotchi | Daily habit: open, check, back up |
| 🎓 **Paw School** | Duolingo | Learn self-custody and privacy in 2-minute bites |
| 🎪 **Playground** | Pokémon Go / Neko Atsume | Social + real life: events, friends, seasons |

---

## 🎓 Paw School

### Skill tree (the pet grows as you learn)
| Stage | Pet looks like | Lessons (2 min each, quiz at the end) | Unlocks |
|---|---|---|---|
| 🥚 **Egg** | an egg | Your 12/25 words are your pet's birth certificate. Backup. Who can see what. | Egg hatches when the backup is verified |
| 🐣 **Kitten / Puppy** | tiny, clumsy | Receive, send, fees, confirmations, what a node is | First collar. "Sit" trick |
| 🐈 **Street smart** | adult, alert | Scams: fake support, address poisoning, clipboard swap, "send me 1 I send back 2", seed phishing | Scam-radar badge. The pet growls at pasted addresses that differ from the one you scanned |
| 🥷 **Ninja** | hoodie / bandana | Privacy: Monero basics, why change matters, subaddresses, Tor, your own node, coin control on Bitcoin | Ninja outfit. Stealth theme. Own-node setup walkthrough |
| 🛡️ **Guardian** | armour / cape | Cold storage, inheritance plan, multisig basics, what to do if the phone is lost | Cape. "Sleep" sub-wallet explained in pet words |

- Levels are **knowledge + habits + time**, never money.
- Each lesson ends with a **real action**, not just a quiz: "show me your receive QR", "verify word 7 of your backup", "set a PIN".
- **Placement test** at the start: 10 questions. Pass = adult pet, Ninja path open.

### Practice mode: the Garden 🌱
- A sandbox with **play money** (testnet / stagenet coins). Newcomers send, receive, mess up, and nothing is lost.
- The pet says: "This is the garden. Nothing here is real. Break things."
- Graduating from the garden (3 successful practice sends) unlocks the real "Play" action with a friendly warning.
- The single biggest Duolingo idea: **practice before it counts.**

### Streaks and daily quests
| Mechanic | PawPaw version | Guardrail |
|---|---|---|
| Daily streak | "Water day": open the app once, the pet syncs | Only counts opening. No spending needed |
| Streak freeze | "Nap day": earned every 7-day streak, never bought | Max 2 banked. No paid freezes, ever |
| Streak broken | Pet is sleepy, not angry. "Missed you. Streak restarts, badges stay." | Badges and levels are never taken away |
| Daily quests (max 3) | "Read 1 lesson", "Check 1 address before sending", "Verify backup word #N" | Rotates. All doable in 3 minutes |
| Weekly challenge | "Receive from 1 friend", "Visit 1 meetup", "Switch to your own node" | Opt-in. Ignoring it has no cost |

### Health ring = security score
A ring around the pet, 0–100, shown as fur shininess ✨. Fills with: backup verified · PIN/biometrics · app updated · own node or Tor · duress PIN · no address reuse. **Balance never counts.** Tap the ring → the pet tells you the one thing to fix.

---

## 🎪 Playground (social + real life, all opt-in)

| Idea | How it works | Privacy check |
|---|---|---|
| 🎟️ **Event check-in** | Scan the meetup QR at the door → collar tag for that event | QR holds an event key only. No address leaves the phone |
| 🧢 **Costumes & tags** | Event costumes, seasonal ones (Halloween, Monero's birthday 18 Apr, Bitcoin Pizza Day 22 May) | Local unlock codes, nothing tracked |
| 🍪 **Treats** | Send a tiny amount + a cute wrapper to a friend's pet. The receiver sees the treat animation | A normal transaction with a note. No extra server |
| 📸 **Pet wall** | At events, everyone's pet on a shared screen. Pets "meet" | Phones show a local image, nothing uploaded |
| 🏘️ **Pets hang out** | Sniff (in person), a Pack of friends, event rooms, mentoring → [social.md](social.md) | Pet key ≠ wallet key. Nothing about coins leaves the phone |
| 🏆 **Leagues** | ❌ Not doing global leagues. They need a server and breed anxiety | Replaced by event-only, in-person contests |
| 🏷️ **Collar tags** | Attendance badges done right, see below | Off-chain by default |
| 📱 **Home-screen widget** | The pet on the phone's home screen: mood + streak + health ring. No notification needed | Visible, silent |

### Collar tags: the attendance badge that cannot die
POAP, the best-known attendance badge, went into maintenance mode in 2026 after 7.6M badges and 46k issuers. It died of its business model, not of demand. PawPaw's version costs nothing to run and leaks nothing:

| | How |
|---|---|
| **Issue** | The organiser holds one signing key per event. The door QR (or NFC sticker) carries a signed stamp: event name, date, city, a one-time code. No server at the venue |
| **Collect** | Scan → the wallet verifies the signature against the organiser's public key → the tag appears on the collar, a costume unlocks. Stored on the phone, inside the wallet backup |
| **Show off** | Tap a tag → share card (image) with the pet wearing it. Anyone can verify the signature offline. No address, no balance on the card |
| **Privacy** | Nothing leaves the phone. No chain, so attendance is never linked to an address. Lose the phone, restore from seed → tags come back |
| **Export, opt-in, later** | For people who *want* it public: publish the tag as a Nostr badge (NIP-58) under a key of their choice. No gas, no chain. On-chain minting only on request, never the default |
| **Fun** | Rare tags: first 50 at the door, speakers, volunteers, "survived the afterparty". Tags from 3 cities = globetrotter collar |

Why not on-chain first: a privacy wallet publishing "this address was at a meetup on 14 Oct" is the opposite of the point. The chain was never the valuable part; the memory was.

---

## 🔗 How the three layers lock together

**One progress bar: the pet's growth stage.** No separate XP, coins or points. Each stage needs a bit of all three layers, so nobody grows by grinding one.

| To reach | 🐾 Care (habits) | 🎓 School (knowledge) | 🎪 Playground (people) |
|---|---|---|---|
| 🐣 Kitten / Puppy | backup verified (hatch) | Egg lessons done | none |
| 🐈 Street smart | 7-day streak | Kitten + scam lessons, 3 Garden practice sends | 1 real receive from a human |
| 🥷 Ninja | 30 days of care, health ring ≥ 70 | privacy lessons, own node or Tor on | 1 event check-in |
| 🛡️ Guardian | sleep wallet set up | inheritance + cold storage lessons | gave 1 treat to a friend |

Learning is fun because the pet grows, the pet grows because you did something real, and the real thing is safe because you practised it in the Garden first.

## 🚀 The newcomer journey (first 30 days)
| When | What happens | Feeling |
|---|---|---|
| Day 0 | Download. Pick cat or dog. Egg. "Your 12 words are my birth certificate." Write them down. Verify. **Hatch.** 0 coins, and that is fine | "I made a thing" |
| Day 1–3 | Water the pet daily (open the app). Lesson: receive, send, fees. Into the **Garden**: play money, 3 practice sends | "I know how this works" |
| Day 4–7 | Scam lessons. The pet learns Growl. Streak 7 → first nap day | "I can't be fooled" |
| Day 7–14 | **First real coins.** At a meetup a friend sends a treat. The pet does zoomies. Street smart unlocked | "I'm in" |
| Day 14–30 | Feed weekly (receive), play (send to a friend), bath (security hygiene). Health ring climbs. Ninja path opens: "want to see what nobody else can see?" | "I'm good at this" |
| Day 30+ | Ninja: own node, Monero, Tor. Treats to friends bring their pets in. Guardian later | "I teach others" |

**The event is the on-ramp.** No exchange, no KYC, no card on day 1. A human gives you your first coins as a treat.

---

## 🚫 What we refuse (the dark-pattern list)
- Guilt notifications, "your pet is dying", countdown timers.
- Paid streak freezes, loot boxes, gacha, random drops you can buy.
- Mood or growth tied to balance, deposits or trading volume.
- Leaderboards or "friends" that leak addresses or balances.
- Rewards in coins or tokens.
- More than 1 notification per day unless the user opts in.

## ✂️ MVP cut (first shippable version)
- Egg → Kitten/Puppy onboarding (backup = hatching)
- Care loop: water / feed / play / bath
- Health ring (security score) on the pet
- 5 lessons for Kitten stage + Street smart, with 1 real action each
- Daily streak + nap day, no quests yet
- 3 cosmetics: first collar, scam-radar badge, one event costume
- Later: Garden practice mode, Ninja path, widget, treats, pack.

## 📏 How we know it works
- % of users with a **verified backup at day 7** (the number self-custody wallets fail on)
- Day-7 and day-30 **return rate**
- Lessons completed per user · health ring average · event check-ins
