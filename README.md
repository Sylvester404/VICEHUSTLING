# 🌴 VICEHUSTLING

**A drug dealing career for GTA VI story mode.** Start with nothing in Vice City and work your way up from corner dealer to kingpin, in free roam.

**Version 1.4.0** · GTA VI build 1.0.2.1 · VODKA or larp (CNF) · VISE 0.5.0 or newer

### ⬇️ [Download the latest release](../../releases/latest)

| File | What it is |
|---|---|
| `VICEHUSTLING-1.4.0.zip` | The easy way. Unzip and double-click **Install.bat**. |
| `VICEHUSTLING-1.4.0-VODKA.zip` | The same mod, to copy into your VODKA folder by hand. |

---

## 💊 What you can do

- 📱 **Deal from your phone.** The TRAP app on your phone takes orders and shows your heat, your BuckMe balance and your spots. Customers text and call you.
- 🤝 **Sell hand to hand.** The customer walks up, hands you the cash and takes the package from your hand. Or pull up beside them and sell from your car.
- 🎁 **Hand out samples** to people on the street to win new customers.
- 🔌 **Buy from the Plug**, then find four better ones: a dock worker, a chemist, a grower and a cartel man with armed guards.
- 🚢 **Import by the kilo.** Order through the cartel, collect the package at Port Vice City, put it in a boot and get it home past the police and other crews.
- 🏠 **Buy trap houses.** Six houses, $10,000 to $60,000, each with a drug lab and a front door you lock.
- 🍳 **Cook.** Crystal, MDMA, Percocets, Acid, Purple Drank, THC Vapes and Crack, on the game's own lab gear.
- 🌿 **Grow weed.** Plant, water and harvest by the ounce. Buy a grow room for 12 pots.
- 👷 **Hire workers.** Cooks and growers keep working while you are out dealing.
- 🔫 **Take the hoods.** 21 territories held by 8 gangs. Kill 30 of a gang's men in 3 waves and the territory is yours. Your turf pays every day and your own men hang out on it.
- 🧍 **Run corners.** Hire a crew, put them on a corner, collect the cash, take bodyguards.
- 🚨 **Stay out of trouble.** Heat brings undercover police, stop-and-search and raids. Some customers are robbers, and some drop-offs are a gang's trap.
- 👑 **Make a name.** Corner dealer, Ounce dealer, Weight mover, Kingpin. A bigger name brings bigger orders and unlocks corners and workers.

A tutorial in the game walks you through all of it, one step at a time.

## ✨ New in 1.4.0

- 🤝 **The hand-over**: cash from the customer, then the package from your hand, with the game's own clips. Samples and buys from a plug are hand-overs too.
- 🎒 **Bags**: a backpack when you carry more than an ounce, a duffel bag over a pound.
- 🔌 **More plugs to find**, each cheaper than the first, and up to 15% off as they come to trust you.
- 🚢 **Imports**: 1 to 10 kilos by sea to Port Vice City.
- 🔫 **Fuller gang turf**: 20 men a territory, and wars counted down on the game's objective line.
- 📞 The phone goes to your ear when you take an order, and the Crack pot goes straight onto the stove.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## 📋 What you need

- **GTA VI build 1.0.2.1** (the Xbox Series build) that already plays on PC through **VODKA** or **larp (CNF)**.
- **VISE 0.5.0 or newer** installed in the game's folder. For VODKA, run VISE's `Install-VISE.cmd` and choose the folder with `vodka.exe`.
- A controller is best. Xbox pads and the DualSense both work. Keyboard keys are listed below.

Other builds of the game will not work: the helper plugin is made for this one.

## 🛠️ Install

### The easy way

1. Close the game.
2. Download `VICEHUSTLING-1.4.0.zip` from [Releases](../../releases/latest) and unzip it anywhere. Do not run it from inside the zip.
3. Double-click **Install.bat**. It finds VODKA or larp by itself. If it cannot, drag your game folder (the one with `vodka.exe`) into its window.
4. Start the game and load your save.
5. Take out your phone and open **TRAP**, the round plug icon.

Install.bat keeps a copy of anything it replaces in a `backup` folder, and fixes the `vise.ini` settings that stop VISE mods from showing. Run it again any time to repair or update.

### By hand (VODKA)

1. Close the game. Download `VICEHUSTLING-1.4.0-VODKA.zip` and unzip it.
2. Copy everything inside `COPY INTO YOUR VODKA FOLDER` into the folder with `vodka.exe`. Say yes to merging folders and replacing files.
3. In `vise.ini`, under `[vise]`, set `enable_overlay = true`.
4. If `plugins\vise-mnk.asi` is in your VODKA folder, move it out. It makes a fake controller that takes your real one's place.
5. Start the game.

### Updating

Install the same way over the old version. Your progress is kept. Start the game anew afterwards, because the helper plugin loads when the game starts.

## 🚀 Your first hour

1. Open **TRAP** on your phone. Page SPOTS sets a route to the Plug, the charger icon on your map.
2. Lock on to the Plug (hold the left trigger) and press Triangle / Y. He sells ounces for the cash you carry.
3. Walk into the kitchen of any home. It becomes a **Cooker**: break your ounces down into grams there.
4. Page ORDERS, **Start dealing**. Take an order and follow the dollar sign on your map.
5. At the customer, lock on and press Triangle / Y to hand it over.

## 🎮 Controls

| Controller | What it does |
|---|---|
| TRAP icon on the phone | Open the app (B closes it) |
| D-pad | Up and down, previous and next page |
| A | Do what the row says |
| Hold LB + A / LB + B | Take or ignore a text or call |
| Hold LB + X | Book the order for later |
| Left trigger + Triangle / Y | Sell to the customer you are locked on to, open the Plug's menu, offer a sample |
| Triangle / Y | Use a drug lab, a Cooker, cook gear, a plant pot, the import package, a car's boot |
| Hold Triangle / Y | Lock or unlock your trap house door |

On a DualSense, LB is L1, A is X, B is O and X is Square.

| Keyboard | What it does |
|---|---|
| O | Close the app |
| Ctrl + O | Start or stop dealing |
| I / K, J / L | Up and down, previous and next page |
| U | Do what the row says |
| Y / N | Take or ignore a text, hand over or cancel |
| H | Book the order for later |

## ❓ If nothing shows in the game

Run **Install.bat** again with the game closed. It checks and repairs the usual causes. If that does not help, open `vise.log` in the game's folder after starting the game:

- **The file is old or missing:** VISE is not running. Install VISE again.
- **No `drug_dealer: loaded` line:** VISE is older than 0.5.0, or `max_scripts` in `vise.ini` is too low.
- **"the overlay is off":** `enable_overlay = true` is missing from `vise.ini`.
- **The app shows but no customer or cash ever arrives:** `plugins\drug-inv.asi` is missing, or the game is not build 1.0.2.1.
- **Your controller stops working on VODKA:** move `plugins\vise-mnk.asi` out of the folder.

## 🗑️ Uninstall

Close the game and double-click **Uninstall.bat**. It removes the mod's files and keeps your progress. To start over, also delete the `drug_*.json` files in `scripts\.data`.

## 📚 More

- [docs/GUIDE.md](docs/GUIDE.md): the full guide, with every feature, price and known problem.
- [docs/DETAILS.txt](docs/DETAILS.txt): every rule and number.
- [CHANGELOG.md](CHANGELOG.md): what changed in each version.
- [source/README-SOURCE.txt](source/README-SOURCE.txt): the helper plugin and loader source in C, and how to build them. The scripts in `scripts` are their own source.

Every script starts with a `CONFIG` block of prices, chances and timings. Change a number, save, and the script reloads while the game runs.

## ⚖️ Licence

[CC BY-NC 4.0](LICENSE) by sylvester. Share it and change it with credit, but not for commercial use.

A fan-made mod, not made or endorsed by the game's publisher. Use it at your own risk and keep a copy of your save.
