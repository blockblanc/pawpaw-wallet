# 🦮 Unleashed: the pet as an agent with pocket money

A toggle that takes the pet off the leash, so it can act on its own with small amounts. Design stage, not in the MVP. It works because the pet gets pocket money, not the keys to the house.

## 📏 The one rule
**The pet can only ever lose its pocket money.** The limits are plain code in the wallet. The pet's "brain" cannot change them, however clever or confused it gets.

## 👛 The pocket-money model
- The pet has its **own small pouch**: a separate sub-wallet. You put money in. It can spend only that.
- Your main wallet and your savings are out of reach. Always.
- You set: how much per week, the most per payment, and who it may pay.
- **Whistle** 📯: one tap calls the pet back. Everything stops, the pouch returns to you.
- **Diary** 📔: every action in plain words. "Today I buried 2 bones and gave Mochi a treat."

## 🪢 Three leash lengths
| Leash | The pet... | You... | Brain |
|---|---|---|---|
| 🔗 **On leash** (default) | suggests: "shall I bury this?" | tap yes or no each time | none needed |
| 🧵 **Long leash** | follows rules you wrote: every Friday save 5, tip this creator monthly | set the rules once | simple rules, no AI |
| 🦮 **Unleashed** | decides by itself inside the pouch and the list you approved | read the diary, whistle when you want | small AI model, on the phone |

## 🎭 How it "expresses itself"
The pet's character (from [onboarding.md](onboarding.md) and how you raised it) shapes what it does with its pouch:
| It may | Looks like | Risk |
|---|---|---|
| 🦴 **Bury bones** | moves small amounts into your savings by itself. Dog buries, cat hides it under the sofa | none: the money stays yours |
| 🍪 **Give treats** | sends a small treat to a friend's pet on their birthday or streak | small, friends only |
| 💝 **Tip and donate** | supports the creators and causes on your list | small, your list only |
| 🎟️ **Pay for small things** | a donation at a meetup door, a coffee at a listed merchant | small, your list only |

It chooses **when, how much and which one from your list**. It never invents a new address.

## 🚫 Never
- **No trading, no "the pet grows your money".** That is how beginners lose money, it draws the wrong crowd, and it is the part most likely to need a licence.
- No address that you did not approve yourself. This is what stops a scam message or a poisoned QR from steering the pet.
- No happier pet for a fatter pouch. A leashed pet is exactly as happy as an unleashed one. (Our rule: mood never depends on spending.)
- No cloud brain that sees your transactions. On the phone, or not at all.
- Not on by default, and not for newcomers: it unlocks after the Guardian lessons, with its own lesson first.

## ⚠️ What we do not know yet (unverified)
- **Law:** does a wallet that spends by itself count as a regulated service in the EU (MiCA) or under app store rules? Not checked. Must be checked with a lawyer before any build.
- **Tech:** can a model small enough for a phone make sensible choices? To test.
- **Security review:** this is key-handling code. It needs the human reviewer more than anything else in PawPaw.

## ✂️ Build order
- [ ] Not in the MVP.
- [ ] v2: pouch + **bury bones** on a long leash (rules, no AI). Safe, charming, useful.
- [ ] v3: treats and tips on a long leash.
- [ ] v4: Unleashed with an on-phone brain, after the legal check and a security review.

## 💡 Why it is worth it
- Nobody has a wallet where the agent is a character you raised and trust step by step. "Leash length" explains agent permissions better than any settings page.
- It is a live lesson in the question of the decade: how much freedom do you give an AI with your money? PawPaw's answer: pocket money, a whistle and a diary.
