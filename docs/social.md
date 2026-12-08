# 🐾🐾 Social layer: pets hang out, wallets stay private

Part of the Playground in [gamification.md](gamification.md). Rule zero: **the pet has its own identity, separate from the wallet.** Friends see a cat named Mochi with a Ninja hoodie and a 23-day streak. They never see an address or a balance.

## How identity works
- Each pet gets a **pet key** (a Nostr keypair) created on hatch, stored in the wallet backup, unrelated to any coin key.
- The pet's public card: name, species, costume, collar tags, streak *number*, growth stage. That's all. No balance, no address, no real name.
- Social is **off by default**. Turning it on is a Street-smart lesson ("what your pet shares, and what it never does").
- Nostr = public relays run by others, no project server, no accounts. Risk: relay spam, so only **mutual** friends can interact.

## Three ways to hang out
| | 🤝 **Sniff** (in person) | 🏘️ **Pack** (online, friends) | 🌳 **Dog park / cat café** (rooms) |
|---|---|---|---|
| What | Two phones meet: scan each other's QR (or tap NFC). Pets sniff, become friends, both get a "met Mochi" memory | A small group of pets. You see them on your home screen, visit, leave treats, do weekly co-op quests | A shared room per event or city. Everyone who opted in at a meetup sees the pets present that night |
| Needs | Nothing. Fully offline | Nostr relays (public) | Nostr, one room key per event, ephemeral (room closes after 24h) |
| Phase | **MVP** | v2 | v3 |
| Inspired by | Nintendo StreetPass, Pokémon Go buddy | Animal Crossing visits | Neko Atsume, Club Penguin |

## Things pets do together
| Feature | What it looks like | Underneath |
|---|---|---|
| **Treat** 🍪 | "Give Mochi a treat" → pick amount → Mochi's owner sees the pet eat it with a note | Encrypted Nostr DM asks for a fresh address (Monero subaddress / Bitcoin silent payment). Then a normal transaction. No address ever appears on a public relay |
| **Playdate** 🎾 | Both pets opened on the same day → duo animation, playdate counter | Compares daily "watered" flags between mutual friends. Number only |
| **Co-op quest** 🏆 | "All of us water our pets 7 days in a row" → everyone gets the Pack tag | Streak numbers shared inside the pack. Fails softly: no shaming, just "4 of 6, almost" |
| **Big sibling** 👩‍🏫 | An experienced pet adopts a newbie. When the newbie reaches Street smart, both get Mentor / Graduate tags. "Mochi brought in 7 pets" | **The newcomer engine.** Every meetup regular becomes an onboarder with a visible, bragging-rights score |
| **Visit** 🏠 | Walk into a friend's pet home: their costume, tags, a sticker wall you can leave a sticker on | Stickers via encrypted DM. Max 1/day per friend, no text at first (stickers only = no moderation problem) |
| **Group photo** 📸 | At events: all pets in the room on the projector, one tap to join | Room key from the door QR. Image rendered locally from pet cards |
| **Pet wall of fame** 🏅 | Per event: most tags, longest streak, most newbies onboarded. In-room only, that night only | No global leaderboard. Resets. Nothing persists on a server |

## Never
- Balances, addresses, transaction history, real names, location beyond "was at this event".
- Public leaderboards, follower counts, "online now" status.
- Text chat in v1 (moderation + abuse). Stickers and treats only. Text maybe later, between mutual friends only.
- Pet key reused as a payment key. A leaked pet key means someone can impersonate Mochi, not spend Mochi's coins.
- Anything that works without the user flipping social **on** in a lesson.

## Build order
- MVP: **Sniff** (offline QR meet) + "friends met" list + duo animation
- v2: pet key on Nostr, **Pack**, Treats via encrypted DM, Big sibling tags
- v3: event rooms, group photo, wall of fame
- Later: stickers, text between friends, custom pet homes
