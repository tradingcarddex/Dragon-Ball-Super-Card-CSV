# Dragon Ball Super Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Dragon Ball Super Card Game set (**101 sets**, **15,566 cards**).

**Browse the full [Dragon Ball Super Card Database](https://dragonballsuper.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Dragon Ball Super Card Game set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://dragonballsuper.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Dragon-Ball-Super-Card-CSV/main/sets/DBS-Galactic-Battle.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Dragon-Ball-Super-Card-CSV/main/sets/DBS-Galactic-Battle.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Dragon-Ball-Super-Card-CSV/main/sets/DBS-Galactic-Battle.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Dragon-Ball-Super-Card-CSV/main/sets/DBS-Galactic-Battle.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Dragon Ball Super Card Database](https://dragonballsuper.tradingcarddex.com/database) covers every Dragon Ball Super Card Game set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Dragon Ball Super Card Database](https://dragonballsuper.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Dragon Ball Super Card CSV Index

**Total: 101 sets (15,566 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [5th Anniversary Set](https://dragonballsuper.tradingcarddex.com/sets/5th-anniversary-set-card-list) | 113 | [`sets/DBS-5th-Anniversary-Set.csv`](sets/DBS-5th-Anniversary-Set.csv) |
| [Assault of the Saiyans](https://dragonballsuper.tradingcarddex.com/sets/assault-of-the-saiyans-card-list) | 266 | [`sets/DBS-Assault-of-the-Saiyans.csv`](sets/DBS-Assault-of-the-Saiyans.csv) |
| [Assault of the Saiyans Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/assault-of-the-saiyans-pre-release-cards-card-list) | 108 | [`sets/DBS-Assault-of-the-Saiyans-Pre-Release-Cards.csv`](sets/DBS-Assault-of-the-Saiyans-Pre-Release-Cards.csv) |
| [Battle Evolution Booster](https://dragonballsuper.tradingcarddex.com/sets/battle-evolution-booster-card-list) | 238 | [`sets/DBS-Battle-Evolution-Booster.csv`](sets/DBS-Battle-Evolution-Booster.csv) |
| [Beyond Generations](https://dragonballsuper.tradingcarddex.com/sets/beyond-generations-card-list) | 369 | [`sets/DBS-Beyond-Generations.csv`](sets/DBS-Beyond-Generations.csv) |
| [Beyond Generations Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/beyond-generations-pre-release-cards-card-list) | 60 | [`sets/DBS-Beyond-Generations-Pre-Release-Cards.csv`](sets/DBS-Beyond-Generations-Pre-Release-Cards.csv) |
| [Chromatic Ascension](https://dragonballsuper.tradingcarddex.com/sets/chromatic-ascension-card-list) | 197 | [`sets/DBS-Chromatic-Ascension.csv`](sets/DBS-Chromatic-Ascension.csv) |
| [Clash of Fates](https://dragonballsuper.tradingcarddex.com/sets/clash-of-fates-card-list) | 126 | [`sets/DBS-Clash-of-Fates.csv`](sets/DBS-Clash-of-Fates.csv) |
| [Collector's Selection Vol. 1](https://dragonballsuper.tradingcarddex.com/sets/collector-s-selection-vol-1-card-list) | 19 | [`sets/DBS-Collectors-Selection-Vol-1.csv`](sets/DBS-Collectors-Selection-Vol-1.csv) |
| [Collector's Selection Vol. 2](https://dragonballsuper.tradingcarddex.com/sets/collector-s-selection-vol-2-card-list) | 19 | [`sets/DBS-Collectors-Selection-Vol-2.csv`](sets/DBS-Collectors-Selection-Vol-2.csv) |
| [Collector's Selection Vol. 3](https://dragonballsuper.tradingcarddex.com/sets/collector-s-selection-vol-3-card-list) | 19 | [`sets/DBS-Collectors-Selection-Vol-3.csv`](sets/DBS-Collectors-Selection-Vol-3.csv) |
| [Colossal Warfare](https://dragonballsuper.tradingcarddex.com/sets/colossal-warfare-card-list) | 238 | [`sets/DBS-Colossal-Warfare.csv`](sets/DBS-Colossal-Warfare.csv) |
| [Critical Blow](https://dragonballsuper.tradingcarddex.com/sets/critical-blow-card-list) | 289 | [`sets/DBS-Critical-Blow.csv`](sets/DBS-Critical-Blow.csv) |
| [Critical Blow Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/critical-blow-pre-release-cards-card-list) | 60 | [`sets/DBS-Critical-Blow-Pre-Release-Cards.csv`](sets/DBS-Critical-Blow-Pre-Release-Cards.csv) |
| [Cross Spirits](https://dragonballsuper.tradingcarddex.com/sets/cross-spirits-card-list) | 321 | [`sets/DBS-Cross-Spirits.csv`](sets/DBS-Cross-Spirits.csv) |
| [Cross Spirits Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/cross-spirits-pre-release-cards-card-list) | 68 | [`sets/DBS-Cross-Spirits-Pre-Release-Cards.csv`](sets/DBS-Cross-Spirits-Pre-Release-Cards.csv) |
| [Cross Worlds](https://dragonballsuper.tradingcarddex.com/sets/cross-worlds-card-list) | 238 | [`sets/DBS-Cross-Worlds.csv`](sets/DBS-Cross-Worlds.csv) |
| [Dawn of the Z-Legends](https://dragonballsuper.tradingcarddex.com/sets/dawn-of-the-z-legends-card-list) | 326 | [`sets/DBS-Dawn-of-the-Z-Legends.csv`](sets/DBS-Dawn-of-the-Z-Legends.csv) |
| [Dawn of the Z-Legends Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/dawn-of-the-z-legends-pre-release-cards-card-list) | 69 | [`sets/DBS-Dawn-of-the-Z-Legends-Pre-Release-Cards.csv`](sets/DBS-Dawn-of-the-Z-Legends-Pre-Release-Cards.csv) |
| [Destroyer Kings](https://dragonballsuper.tradingcarddex.com/sets/destroyer-kings-card-list) | 251 | [`sets/DBS-Destroyer-Kings.csv`](sets/DBS-Destroyer-Kings.csv) |
| [Destroyer Kings Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/destroyer-kings-pre-release-cards-card-list) | 60 | [`sets/DBS-Destroyer-Kings-Pre-Release-Cards.csv`](sets/DBS-Destroyer-Kings-Pre-Release-Cards.csv) |
| [Draft Box 04 - Dragon Brawl](https://dragonballsuper.tradingcarddex.com/sets/draft-box-04-dragon-brawl-card-list) | 177 | [`sets/DBS-Draft-Box-04-Dragon-Brawl.csv`](sets/DBS-Draft-Box-04-Dragon-Brawl.csv) |
| [Draft Box 05 - Divine Multiverse](https://dragonballsuper.tradingcarddex.com/sets/draft-box-05-divine-multiverse-card-list) | 287 | [`sets/DBS-Draft-Box-05-Divine-Multiverse.csv`](sets/DBS-Draft-Box-05-Divine-Multiverse.csv) |
| [Draft Box 06 - Giant Force](https://dragonballsuper.tradingcarddex.com/sets/draft-box-06-giant-force-card-list) | 146 | [`sets/DBS-Draft-Box-06-Giant-Force.csv`](sets/DBS-Draft-Box-06-Giant-Force.csv) |
| [Draft Boxes](https://dragonballsuper.tradingcarddex.com/sets/draft-boxes-card-list) | 3 | [`sets/DBS-Draft-Boxes.csv`](sets/DBS-Draft-Boxes.csv) |
| [Dragon Ball Super Battle Set Bundles](https://dragonballsuper.tradingcarddex.com/sets/dragon-ball-super-battle-set-bundles-card-list) | 5 | [`sets/DBS-Dragon-Ball-Super-Battle-Set-Bundles.csv`](sets/DBS-Dragon-Ball-Super-Battle-Set-Bundles.csv) |
| [Dragon Ball Super: Miscellaneous Sealed Product](https://dragonballsuper.tradingcarddex.com/sets/dragon-ball-super-miscellaneous-sealed-product-card-list) | 5 | [`sets/DBS-Dragon-Ball-Super-Miscellaneous-Sealed-Product.csv`](sets/DBS-Dragon-Ball-Super-Miscellaneous-Sealed-Product.csv) |
| [Expansion Deck Box Set 01: Mighty Heroes](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-01-mighty-heroes-card-list) | 15 | [`sets/DBS-Expansion-Deck-Box-Set-01-Mighty-Heroes.csv`](sets/DBS-Expansion-Deck-Box-Set-01-Mighty-Heroes.csv) |
| [Expansion Deck Box Set 02: Dark Demon's Villains](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-02-dark-demon-s-villains-card-list) | 15 | [`sets/DBS-Expansion-Deck-Box-Set-02-Dark-Demons-Villains.csv`](sets/DBS-Expansion-Deck-Box-Set-02-Dark-Demons-Villains.csv) |
| [Expansion Deck Box Set 03: Ultimate Box](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-03-ultimate-box-card-list) | 61 | [`sets/DBS-Expansion-Deck-Box-Set-03-Ultimate-Box.csv`](sets/DBS-Expansion-Deck-Box-Set-03-Ultimate-Box.csv) |
| [Expansion Deck Box Set 04: Unity of Saiyans](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-04-unity-of-saiyans-card-list) | 9 | [`sets/DBS-Expansion-Deck-Box-Set-04-Unity-of-Saiyans.csv`](sets/DBS-Expansion-Deck-Box-Set-04-Unity-of-Saiyans.csv) |
| [Expansion Deck Box Set 05: Unity of Destruction](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-05-unity-of-destruction-card-list) | 9 | [`sets/DBS-Expansion-Deck-Box-Set-05-Unity-of-Destruction.csv`](sets/DBS-Expansion-Deck-Box-Set-05-Unity-of-Destruction.csv) |
| [Expansion Deck Box Set 07: Magnificent Collection - Fusion Hero](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-07-magnificent-collection-fusion-hero-card-list) | 38 | [`sets/DBS-Expansion-Deck-Box-Set-07-Magnificent-Collection-Fusion-Hero.csv`](sets/DBS-Expansion-Deck-Box-Set-07-Magnificent-Collection-Fusion-Hero.csv) |
| [Expansion Deck Box Set 08: Magnificent Collection - Forsaken Warrior](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-08-magnificent-collection-forsaken-warrior-card-list) | 34 | [`sets/DBS-Expansion-Deck-Box-Set-08-Magnificent-Collection-Forsaken-Warrior.csv`](sets/DBS-Expansion-Deck-Box-Set-08-Magnificent-Collection-Forsaken-Warrior.csv) |
| [Expansion Deck Box Set 09: Saiyan Surge](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-09-saiyan-surge-card-list) | 12 | [`sets/DBS-Expansion-Deck-Box-Set-09-Saiyan-Surge.csv`](sets/DBS-Expansion-Deck-Box-Set-09-Saiyan-Surge.csv) |
| [Expansion Deck Box Set 10: Namekian Surge](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-10-namekian-surge-card-list) | 13 | [`sets/DBS-Expansion-Deck-Box-Set-10-Namekian-Surge.csv`](sets/DBS-Expansion-Deck-Box-Set-10-Namekian-Surge.csv) |
| [Expansion Deck Box Set 11: Universe 7 Unison](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-11-universe-7-unison-card-list) | 14 | [`sets/DBS-Expansion-Deck-Box-Set-11-Universe-7-Unison.csv`](sets/DBS-Expansion-Deck-Box-Set-11-Universe-7-Unison.csv) |
| [Expansion Deck Box Set 12: Universe 11 Unison](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-12-universe-11-unison-card-list) | 14 | [`sets/DBS-Expansion-Deck-Box-Set-12-Universe-11-Unison.csv`](sets/DBS-Expansion-Deck-Box-Set-12-Universe-11-Unison.csv) |
| [Expansion Deck Box Set 14: Battle Advanced](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-14-battle-advanced-card-list) | 6 | [`sets/DBS-Expansion-Deck-Box-Set-14-Battle-Advanced.csv`](sets/DBS-Expansion-Deck-Box-Set-14-Battle-Advanced.csv) |
| [Expansion Deck Box Set 15: Battle Enhanced](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-15-battle-enhanced-card-list) | 6 | [`sets/DBS-Expansion-Deck-Box-Set-15-Battle-Enhanced.csv`](sets/DBS-Expansion-Deck-Box-Set-15-Battle-Enhanced.csv) |
| [Expansion Deck Box Set 16: Ultimate Deck](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-16-ultimate-deck-card-list) | 11 | [`sets/DBS-Expansion-Deck-Box-Set-16-Ultimate-Deck.csv`](sets/DBS-Expansion-Deck-Box-Set-16-Ultimate-Deck.csv) |
| [Expansion Deck Box Set 17: Saiyan Boost](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-17-saiyan-boost-card-list) | 6 | [`sets/DBS-Expansion-Deck-Box-Set-17-Saiyan-Boost.csv`](sets/DBS-Expansion-Deck-Box-Set-17-Saiyan-Boost.csv) |
| [Expansion Deck Box Set 18: Namekian Boost](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-18-namekian-boost-card-list) | 9 | [`sets/DBS-Expansion-Deck-Box-Set-18-Namekian-Boost.csv`](sets/DBS-Expansion-Deck-Box-Set-18-Namekian-Boost.csv) |
| [Expansion Deck Box Set 20: Ultimate Deck 2022](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-20-ultimate-deck-2022-card-list) | 21 | [`sets/DBS-Expansion-Deck-Box-Set-20-Ultimate-Deck-2022.csv`](sets/DBS-Expansion-Deck-Box-Set-20-Ultimate-Deck-2022.csv) |
| [Expansion Deck Box Set 22: Ultimate Deck 2023](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-22-ultimate-deck-2023-card-list) | 28 | [`sets/DBS-Expansion-Deck-Box-Set-22-Ultimate-Deck-2023.csv`](sets/DBS-Expansion-Deck-Box-Set-22-Ultimate-Deck-2023.csv) |
| [Expansion Deck Box Set 23: Premium Anniversary Box 2023](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-23-premium-anniversary-box-2023-card-list) | 61 | [`sets/DBS-Expansion-Deck-Box-Set-23-Premium-Anniversary-Box-2023.csv`](sets/DBS-Expansion-Deck-Box-Set-23-Premium-Anniversary-Box-2023.csv) |
| [Expansion Deck Box Set 24: Premium 7th Anniversary Box 2024](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-24-premium-7th-anniversary-box-2024-card-list) | 58 | [`sets/DBS-Expansion-Deck-Box-Set-24-Premium-7th-Anniversary-Box-2024.csv`](sets/DBS-Expansion-Deck-Box-Set-24-Premium-7th-Anniversary-Box-2024.csv) |
| [Expansion Deck Box Set 25: Premium Anniversary Box 2025](https://dragonballsuper.tradingcarddex.com/sets/expansion-deck-box-set-25-premium-anniversary-box-2025-card-list) | 73 | [`sets/DBS-Expansion-Deck-Box-Set-25-Premium-Anniversary-Box-2025.csv`](sets/DBS-Expansion-Deck-Box-Set-25-Premium-Anniversary-Box-2025.csv) |
| [Fearsome Rivals](https://dragonballsuper.tradingcarddex.com/sets/fearsome-rivals-card-list) | 188 | [`sets/DBS-Fearsome-Rivals.csv`](sets/DBS-Fearsome-Rivals.csv) |
| [Fighter's Ambition](https://dragonballsuper.tradingcarddex.com/sets/fighter-s-ambition-card-list) | 296 | [`sets/DBS-Fighters-Ambition.csv`](sets/DBS-Fighters-Ambition.csv) |
| [Galactic Battle](https://dragonballsuper.tradingcarddex.com/sets/galactic-battle-card-list) | 120 | [`sets/DBS-Galactic-Battle.csv`](sets/DBS-Galactic-Battle.csv) |
| [History of Z](https://dragonballsuper.tradingcarddex.com/sets/history-of-z-card-list) | 221 | [`sets/DBS-History-of-Z.csv`](sets/DBS-History-of-Z.csv) |
| [History of Z Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/history-of-z-pre-release-cards-card-list) | 60 | [`sets/DBS-History-of-Z-Pre-Release-Cards.csv`](sets/DBS-History-of-Z-Pre-Release-Cards.csv) |
| [Impact Beyond Dimensions](https://dragonballsuper.tradingcarddex.com/sets/impact-beyond-dimensions-card-list) | 184 | [`sets/DBS-Impact-Beyond-Dimensions.csv`](sets/DBS-Impact-Beyond-Dimensions.csv) |
| [Judge Promotion Cards](https://dragonballsuper.tradingcarddex.com/sets/judge-promotion-cards-card-list) | 221 | [`sets/DBS-Judge-Promotion-Cards.csv`](sets/DBS-Judge-Promotion-Cards.csv) |
| [Legend of the Dragon Balls](https://dragonballsuper.tradingcarddex.com/sets/legend-of-the-dragon-balls-card-list) | 175 | [`sets/DBS-Legend-of-the-Dragon-Balls.csv`](sets/DBS-Legend-of-the-Dragon-Balls.csv) |
| [Legend of the Dragon Balls Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/legend-of-the-dragon-balls-pre-release-cards-card-list) | 60 | [`sets/DBS-Legend-of-the-Dragon-Balls-Pre-Release-Cards.csv`](sets/DBS-Legend-of-the-Dragon-Balls-Pre-Release-Cards.csv) |
| [Malicious Machinations](https://dragonballsuper.tradingcarddex.com/sets/malicious-machinations-card-list) | 272 | [`sets/DBS-Malicious-Machinations.csv`](sets/DBS-Malicious-Machinations.csv) |
| [Malicious Machinations Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/malicious-machinations-pre-release-cards-card-list) | 108 | [`sets/DBS-Malicious-Machinations-Pre-Release-Cards.csv`](sets/DBS-Malicious-Machinations-Pre-Release-Cards.csv) |
| [Miraculous Revival](https://dragonballsuper.tradingcarddex.com/sets/miraculous-revival-card-list) | 239 | [`sets/DBS-Miraculous-Revival.csv`](sets/DBS-Miraculous-Revival.csv) |
| [Mythic Booster](https://dragonballsuper.tradingcarddex.com/sets/mythic-booster-card-list) | 130 | [`sets/DBS-Mythic-Booster.csv`](sets/DBS-Mythic-Booster.csv) |
| [Oversized Cards](https://dragonballsuper.tradingcarddex.com/sets/oversized-cards-card-list) | 13 | [`sets/DBS-Oversized-Cards.csv`](sets/DBS-Oversized-Cards.csv) |
| [Perfect Combination](https://dragonballsuper.tradingcarddex.com/sets/perfect-combination-card-list) | 276 | [`sets/DBS-Perfect-Combination.csv`](sets/DBS-Perfect-Combination.csv) |
| [Power Absorbed](https://dragonballsuper.tradingcarddex.com/sets/power-absorbed-card-list) | 401 | [`sets/DBS-Power-Absorbed.csv`](sets/DBS-Power-Absorbed.csv) |
| [Power Absorbed Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/power-absorbed-pre-release-cards-card-list) | 69 | [`sets/DBS-Power-Absorbed-Pre-Release-Cards.csv`](sets/DBS-Power-Absorbed-Pre-Release-Cards.csv) |
| [Prismatic Clash](https://dragonballsuper.tradingcarddex.com/sets/prismatic-clash-card-list) | 262 | [`sets/DBS-Prismatic-Clash.csv`](sets/DBS-Prismatic-Clash.csv) |
| [Prismatic Clash Release Event](https://dragonballsuper.tradingcarddex.com/sets/prismatic-clash-release-event-card-list) | 75 | [`sets/DBS-Prismatic-Clash-Release-Event.csv`](sets/DBS-Prismatic-Clash-Release-Event.csv) |
| [Promotion Cards](https://dragonballsuper.tradingcarddex.com/sets/promotion-cards-card-list) | 1047 | [`sets/DBS-Promotion-Cards.csv`](sets/DBS-Promotion-Cards.csv) |
| [Realm of the Gods](https://dragonballsuper.tradingcarddex.com/sets/realm-of-the-gods-card-list) | 297 | [`sets/DBS-Realm-of-the-Gods.csv`](sets/DBS-Realm-of-the-Gods.csv) |
| [Realm of the Gods Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/realm-of-the-gods-pre-release-cards-card-list) | 69 | [`sets/DBS-Realm-of-the-Gods-Pre-Release-Cards.csv`](sets/DBS-Realm-of-the-Gods-Pre-Release-Cards.csv) |
| [Revision Pack 2020](https://dragonballsuper.tradingcarddex.com/sets/revision-pack-2020-card-list) | 30 | [`sets/DBS-Revision-Pack-2020.csv`](sets/DBS-Revision-Pack-2020.csv) |
| [Rise of the Unison Warrior](https://dragonballsuper.tradingcarddex.com/sets/rise-of-the-unison-warrior-card-list) | 328 | [`sets/DBS-Rise-of-the-Unison-Warrior.csv`](sets/DBS-Rise-of-the-Unison-Warrior.csv) |
| [Rise of the Unison Warrior (2nd Edition)](https://dragonballsuper.tradingcarddex.com/sets/rise-of-the-unison-warrior-2nd-edition--card-list) | 313 | [`sets/DBS-Rise-of-the-Unison-Warrior-2nd-Edition.csv`](sets/DBS-Rise-of-the-Unison-Warrior-2nd-Edition.csv) |
| [Rise of the Unison Warrior Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/rise-of-the-unison-warrior-pre-release-cards-card-list) | 68 | [`sets/DBS-Rise-of-the-Unison-Warrior-Pre-Release-Cards.csv`](sets/DBS-Rise-of-the-Unison-Warrior-Pre-Release-Cards.csv) |
| [Saiyan Showdown](https://dragonballsuper.tradingcarddex.com/sets/saiyan-showdown-card-list) | 298 | [`sets/DBS-Saiyan-Showdown.csv`](sets/DBS-Saiyan-Showdown.csv) |
| [Saiyan Showdown Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/saiyan-showdown-pre-release-cards-card-list) | 69 | [`sets/DBS-Saiyan-Showdown-Pre-Release-Cards.csv`](sets/DBS-Saiyan-Showdown-Pre-Release-Cards.csv) |
| [Special Anniversary Set](https://dragonballsuper.tradingcarddex.com/sets/special-anniversary-set-card-list) | 119 | [`sets/DBS-Special-Anniversary-Set.csv`](sets/DBS-Special-Anniversary-Set.csv) |
| [Special Anniversary Set 2020](https://dragonballsuper.tradingcarddex.com/sets/special-anniversary-set-2020-card-list) | 116 | [`sets/DBS-Special-Anniversary-Set-2020.csv`](sets/DBS-Special-Anniversary-Set-2020.csv) |
| [Special Anniversary Set 2021](https://dragonballsuper.tradingcarddex.com/sets/special-anniversary-set-2021-card-list) | 118 | [`sets/DBS-Special-Anniversary-Set-2021.csv`](sets/DBS-Special-Anniversary-Set-2021.csv) |
| [Supreme Rivalry](https://dragonballsuper.tradingcarddex.com/sets/supreme-rivalry-card-list) | 299 | [`sets/DBS-Supreme-Rivalry.csv`](sets/DBS-Supreme-Rivalry.csv) |
| [Supreme Rivalry Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/supreme-rivalry-pre-release-cards-card-list) | 68 | [`sets/DBS-Supreme-Rivalry-Pre-Release-Cards.csv`](sets/DBS-Supreme-Rivalry-Pre-Release-Cards.csv) |
| [Theme Selection: History of Son Goku](https://dragonballsuper.tradingcarddex.com/sets/theme-selection-history-of-son-goku-card-list) | 18 | [`sets/DBS-Theme-Selection-History-of-Son-Goku.csv`](sets/DBS-Theme-Selection-History-of-Son-Goku.csv) |
| [Theme Selection: History of Vegeta](https://dragonballsuper.tradingcarddex.com/sets/theme-selection-history-of-vegeta-card-list) | 18 | [`sets/DBS-Theme-Selection-History-of-Vegeta.csv`](sets/DBS-Theme-Selection-History-of-Vegeta.csv) |
| [Three Glorious Fighters](https://dragonballsuper.tradingcarddex.com/sets/three-glorious-fighters-card-list) | 199 | [`sets/DBS-Three-Glorious-Fighters.csv`](sets/DBS-Three-Glorious-Fighters.csv) |
| [Tournament of Power](https://dragonballsuper.tradingcarddex.com/sets/tournament-of-power-card-list) | 177 | [`sets/DBS-Tournament-of-Power.csv`](sets/DBS-Tournament-of-Power.csv) |
| [Tournament Promotion Cards](https://dragonballsuper.tradingcarddex.com/sets/tournament-promotion-cards-card-list) | 1186 | [`sets/DBS-Tournament-Promotion-Cards.csv`](sets/DBS-Tournament-Promotion-Cards.csv) |
| [Ultimate Advent](https://dragonballsuper.tradingcarddex.com/sets/ultimate-advent-card-list) | 196 | [`sets/DBS-Ultimate-Advent.csv`](sets/DBS-Ultimate-Advent.csv) |
| [Ultimate Advent Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/ultimate-advent-pre-release-cards-card-list) | 58 | [`sets/DBS-Ultimate-Advent-Pre-Release-Cards.csv`](sets/DBS-Ultimate-Advent-Pre-Release-Cards.csv) |
| [Ultimate Squad](https://dragonballsuper.tradingcarddex.com/sets/ultimate-squad-card-list) | 298 | [`sets/DBS-Ultimate-Squad.csv`](sets/DBS-Ultimate-Squad.csv) |
| [Ultimate Squad Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/ultimate-squad-pre-release-cards-card-list) | 69 | [`sets/DBS-Ultimate-Squad-Pre-Release-Cards.csv`](sets/DBS-Ultimate-Squad-Pre-Release-Cards.csv) |
| [Union Force](https://dragonballsuper.tradingcarddex.com/sets/union-force-card-list) | 134 | [`sets/DBS-Union-Force.csv`](sets/DBS-Union-Force.csv) |
| [Universal Onslaught](https://dragonballsuper.tradingcarddex.com/sets/universal-onslaught-card-list) | 270 | [`sets/DBS-Universal-Onslaught.csv`](sets/DBS-Universal-Onslaught.csv) |
| [Universal Onslaught Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/universal-onslaught-pre-release-cards-card-list) | 108 | [`sets/DBS-Universal-Onslaught-Pre-Release-Cards.csv`](sets/DBS-Universal-Onslaught-Pre-Release-Cards.csv) |
| [Vermilion Bloodline](https://dragonballsuper.tradingcarddex.com/sets/vermilion-bloodline-card-list) | 297 | [`sets/DBS-Vermilion-Bloodline.csv`](sets/DBS-Vermilion-Bloodline.csv) |
| [Vermilion Bloodline (2nd Edition)](https://dragonballsuper.tradingcarddex.com/sets/vermilion-bloodline-2nd-edition--card-list) | 296 | [`sets/DBS-Vermilion-Bloodline-2nd-Edition.csv`](sets/DBS-Vermilion-Bloodline-2nd-Edition.csv) |
| [Vermilion Bloodline Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/vermilion-bloodline-pre-release-cards-card-list) | 127 | [`sets/DBS-Vermilion-Bloodline-Pre-Release-Cards.csv`](sets/DBS-Vermilion-Bloodline-Pre-Release-Cards.csv) |
| [Vicious Rejuvenation](https://dragonballsuper.tradingcarddex.com/sets/vicious-rejuvenation-card-list) | 295 | [`sets/DBS-Vicious-Rejuvenation.csv`](sets/DBS-Vicious-Rejuvenation.csv) |
| [Vicious Rejuvenation Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/vicious-rejuvenation-pre-release-cards-card-list) | 128 | [`sets/DBS-Vicious-Rejuvenation-Pre-Release-Cards.csv`](sets/DBS-Vicious-Rejuvenation-Pre-Release-Cards.csv) |
| [Wild Resurgence](https://dragonballsuper.tradingcarddex.com/sets/wild-resurgence-card-list) | 296 | [`sets/DBS-Wild-Resurgence.csv`](sets/DBS-Wild-Resurgence.csv) |
| [Wild Resurgence Pre-Release Cards](https://dragonballsuper.tradingcarddex.com/sets/wild-resurgence-pre-release-cards-card-list) | 69 | [`sets/DBS-Wild-Resurgence-Pre-Release-Cards.csv`](sets/DBS-Wild-Resurgence-Pre-Release-Cards.csv) |
| [World Martial Arts Tournament](https://dragonballsuper.tradingcarddex.com/sets/world-martial-arts-tournament-card-list) | 128 | [`sets/DBS-World-Martial-Arts-Tournament.csv`](sets/DBS-World-Martial-Arts-Tournament.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
