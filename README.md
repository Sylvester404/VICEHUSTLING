VICEHUSTLING
============

The drug dealing mod for GTA VI story mode, for **VODKA**.
**Version 1.1.0**, install-by-hand download for VODKA (plugin 0.47.0, script set 163).
For game build 1.0.2.1 (the Xbox Series build run on PC through VODKA) with VISE 0.5.0.

Start from nothing in Vice City and build a drug empire in free roam. Buy wholesale from the
Plug, break it down in your drug lab, cook your own product, grow your own weed, and sell to
customers who text and call you. Keep clear of robbers and the police, hire workers, then take
corners and turf from the game's gangs.

**[Download the latest release](../../releases/latest)**: VICEHUSTLING-1.1.0-VODKA.zip

### What you can do
- **Deal from your phone.** The TRAP app takes orders, shows your heat, your BuckMe balance
  and your spots. Customers text and call; meet them, sell, and build up regulars.
- **Buy from the Plug.** He sells ounces for the cash you carry; break them down into grams at
  a drug lab you set up at any stove, and stash drugs there safely.
- **Cook.** Crystal, MDMA, Percocets, Acid, Purple Drank, THC Vapes and Crack, using the Cook's
  supplies and the game's own lab gear (Pill press, Lab glass, Crack pot) set up where you want it.
  When a cook is done, collect it from the gear.
- **Grow weed.** Plant pots in your drug lab, water them every few minutes, harvest by the ounce.
  Buy a grow room for 12 pots.
- **Hire workers.** Cooks and growers keep working while you are away. Their restocks come out of
  your BuckMe. Lock on to one (L2 / LT) and press Triangle / Y to collect what they made.
- **Run corners.** Hire a crew, put them on corners, collect the cash, and fight off gangs who
  want them back.
- **Make a name.** Corner dealer, Ounce dealer, Weight mover, Kingpin: a bigger name brings
  bigger orders (ounces, pounds, kilos, the big ones with armed guards) and unlocks corners and workers.

### What's new in 1.1.0
Cooking, growing weed, workers and grow rooms; TRAP app purchases paid from BuckMe; finer
placing for gear and pots; prompt timers on cooks and plants; a tutorial that covers growing.
The full list is in [CHANGELOG.md](CHANGELOG.md).


What you need
-------------
- GTA VI build 1.0.2.1 that starts and plays through VODKA. Get that working first.
- VISE 0.5.0 or newer installed in the VODKA folder, the one with vodka.exe in it: run
  VISE's Install-VISE.cmd and choose that folder. Afterwards it holds vise_core.dll,
  vise.ini and the folders plugins and scripts. This version does not run on VISE 0.3.2.
- A controller is best (Xbox pads and the DualSense work). Keyboard keys are listed below.
Other builds of the game will not work: the helper plugin is made for this one.


Install (by hand)
-----------------
1. Close the game. Download VICEHUSTLING-1.1.0-VODKA.zip from the **Releases** page and unpack it anywhere.
2. Open the folder  COPY INTO YOUR VODKA FOLDER. Select everything in it (scripts,
   plugins, mods) and copy it into your VODKA folder, the one with vodka.exe. Say yes when
   Windows asks to merge the folders and to replace files.
   Afterwards your VODKA folder has:
```
     scripts\drug_cook.luau, drug_dealer.luau, drug_dropoff.luau, drug_grow.luau,
             drug_menu.luau, drug_orders.luau, drug_phone.luau, drug_plug.luau,
             drug_streets.luau, drug_tile.luau, drug_ui.luau
     scripts\drug_*.png                 the TRAP icon, the Plug's picture, a wallpaper
     scripts\drug_sounds\               the text tone and the ring
     scripts\lib\drug_turf.luau        (without it: no gang zones or turf wars)
     scripts\lib\drug_spot.luau        (without it: meeting spots are not picked for quiet)
     plugins\drug-inv.asi               the helper plugin
     mods\ViseLoader.dll                starts VISE if another loader took its place
```
3. Open vise.ini (in the VODKA folder) in Notepad. Under [vise] the line must read
```
     enable_overlay = true
```
   Change it or add it, and save. With the overlay off the mod runs but shows nothing.
   If vise.ini has a  max_scripts  line, it must be at least the number of .luau files
   directly in scripts (the mod has 11). If it has a  max_source_bytes  line, make it
   262144 (drug_dealer.luau is over 200 KB).
4. If plugins\\vise-mnk.asi is in your VODKA folder, move it out: it makes a fake controller
   that takes your real one's place in VODKA (VODKA has its own mouse and keyboard).
5. Start VODKA, load your save and take out your phone: the TRAP app is the round plug icon
   on its home screen (or press Triangle / Y with the phone out; O on the keyboard).

About mods\\ViseLoader.dll: VISE normally starts itself through its own xinput1_4.dll. If
another mod loader has taken that file, VISE (and with it this mod) stays off; the small
loader starts it from VODKA's mods folder instead. When VISE has started already it does
nothing, so it is safe to keep. It writes mods\\ViseLoader.log. Its source is
tools\\ViseLoader.source.c.

Updating from an older version: copy the same way and let Windows replace the files. Your
progress stays. The helper plugin is loaded when the game starts: start the game anew.


Your first hour
---------------
The mod walks you through this in the game (the help box, top left), a step at a time.
Turn it off or play it again: the app's SPOTS page, "Tutorial on / off". After the first deal
it goes on to the Cook, a meth cook and growing weed (pot, seed, water, harvest). If you played an older version, it plays
once more from the top after you update (steps you have already done go by on their own).

1. Open the app: take out your phone and pick the round TRAP icon on its home screen. Page
   SPOTS sets a route to the Plug: the charger icon on your map. He is in your phone's
   contacts too. Lock on to him (hold the left trigger) and press Triangle / Y for his menu.
   He sells ounces for the cash you carry and gives you your first three customers.
2. Find a stove in any home. Stand facing it, open the app, page SPOTS, "Set up a drug lab
   here". A floating Triangle now sits over it and the drug lab is on your map: press
   Triangle for the drug lab's list and break ounces down into grams. You can stash drugs
   there too; a stash is safe.
3. Page ORDERS, "Start dealing". Customers text you, and now and then one calls. Take an
   order (hold LB and press A, or Y on the keyboard) and follow the dollar sign on your map.
4. At the customer: hold the left trigger to lock on and press Triangle / Y to hand over.
   Or stop your car beside them, they get in, and you sell the same way.
5. Offer samples to people on the street (lock on, "Offer a sample") to win more customers.

Money earned is your name: Corner dealer, Ounce dealer, Weight mover, Kingpin. A bigger
name brings bigger orders (ounces, pounds, kilos; the big ones come with armed guards).


Cooking (new in 1.1.0)
----------------------
At a drug lab of yours, the drug lab's list has "Cook" (its first row). Pick what to make.
Every drug cooks for 5 minutes, and you can leave: its prompt shows the time left. When it is
done it waits at the gear (or the drug lab) it cooked on, and its prompt says "Collect" and the
drug: press it to take what you made. Crack takes 30 seconds and you stay at the Crack pot,
then collect it the same way. What
you cook goes into your inventory as the game's own drug (an ounce of Crystal, Ecstasy,
Percocets, Acid, Purple Drank; Cannabis Vape Oil for THC Vapes), ready to break down at your
drug lab like an ounce from the Plug. Crack has no game item: it goes into your stash as grams.
Walk away from the Crack pot during a cook and the crack is ruined and the ingredients are gone.
Workers you hire (TRAP app, SPOTS) keep cooking and growing while you are away: lock on to one
(hold L2 / LT) and press Triangle / Y on "Collect" to take what he has made.

```
  Crystal        1 Tub of Chemicals, at the drug lab                  28 g
  MDMA           1 Tub of Chemicals, at the Pill press             28 g
  Percocets      1 Pill powder, at the Pill press                  28 g
  Acid           1 Tub of Chemicals + 1 Blank sheets, at the Lab glass   56 g
  Purple Drank   1 Cough syrup + 1 Soda, at the drug lab              28 g
  THC Vapes      1 Empty carts + 28 g of your Weed, at the drug lab   15 vapes
  Crack          1 Baking soda + 28 g of your Cocaine, at the Crack pot   28 g
```

The Cook sells the supplies from the back of his van, in a car park near Dynamix Fitness, North Mainland:
a lab icon called "The Cook" on your map; "Where is the Cook?" on the drug lab's cook list puts the way on your
satnav. Lock on to him and press Triangle / Y. He also sells the gear, bought once:
Pill press $5,000, Lab glass $3,000, Crack pot $500.
Set the gear up at a drug lab: cook list, "Set up the gear". The piece hovers in front of
you, over the counter, table or floor you face, and goes with you; A / X puts it down there, B / O takes it back. Each piece then has a
Triangle of its own: press it to cook what is made there. "Take up the &lt;piece&gt;" on the same
list takes it away again; it stays yours, to set up at any drug lab.
Crack is a drug of its own now: customers ask for it and corners sell it.


Growing weed (new in 1.1.0)
---------------------------
The Cook's list has "Growing supplies": Plant pot $500, Weed seed $300.
At a drug lab: cook list, "Set up the gear", "Put a plant pot here" (up to 6 pots a drug lab,
within 10 m of the drug lab). Then the Triangle on a pot does what the plant needs:
- Plant seed, on an empty pot.
- Water plant, once in each of the plant's three stages: every 5 minutes.
- Harvest, when it is grown: 15 minutes of play from seed. Plants grow while you are
  away dealing. The pot's prompt counts down to its harvest ("Growing  4:32") and says
  Harvest when it is grown.
A plant gives 3 ounces (84 g) of Weed with no water, and 1 ounce more for each watering:
6 ounces (168 g) when you water it every 5 minutes. Nothing kills a plant; a watering you miss
is weed you miss. The harvest goes into your stash and the pot stays for the next seed.
"Take up a plant pot" takes the pot nearest you back: a grown plant in it is harvested
first, a plant still growing is lost. A police raid on your drug lab tears the
plants out (the pots stay), and plants make a raid more likely when you are hot.


What can go wrong for you
-------------------------
- Cash only. Everything is paid from the cash you carry, and the wallet holds $20,000.
  What does not fit is put aside and comes to you by itself as you make room.
- Stick-ups and traps. Some customers pull a gun, and some drop-offs are a gang's set-up.
  They take everything, then shoot. Kill them and walk up to a body to get the drugs back.
  Loyal customers (5 of 10 or more on page LINE) never do this.
- Heat, 0 to 100, shown in the app. Selling raises it; time and laying low cool it. Hot
  dealers meet undercover police, stop-and-search, and raids on drug labs and corners. The
  police are the game's own: real wanted stars, real arrests.
  "Lawyer clears heat" ($15,000, page ORDERS) wipes it.
- Killed or arrested: the drugs on you are gone. A drug lab's stash is safe.


Corners and turf wars (page TURF WARS)
--------------------------------------
- As a Weight mover you can hire your first corner: stand where you want it, "Hire a corner
  here", $15,000. Your people work it. Give them drugs; they sell and keep 30 percent.
- Every corner after that is taken from a gang. Up to 24 gang zones appear as you go about
  the map and stay for good; zones close together mostly belong to one gang (Kingfishers,
  Guardia, PTT, Final Chapter, San 4 San, La Polilla Negra, Kolt & Associates, M7 Mara).
  Each holds 8 to 12 men, red rings on your map, listed nearest first in the app.
- Taking a zone: fight its men, then their backup, then their shot caller, then hold the
  zone for 2 minutes. Walk up to a body for his share of what the zone held. There is no
  limit on how many corners you run.
- Gangs come back for corners you took, and border gangs attack your corners. Your crew
  texts a warning: be there and kill them all, or your crew fights them alone.
- Every game day each corner pays $300 protection money, plus $100 for each of your other
  corners within 600 m. Collect it with "Collect corner cash".
- Upgrades, bought while you stand on your corner: more men (5 to 8, $5,000), better guns
  (they aim better, $3,000), armour ($4,000). Upgraded corners are attacked less often and
  fight harder, also when you are away.
- What a corner holds is its stash: the gang that attacks it is after that. Hold an attack
  yourself and your crew pays you $1,000 plus a quarter of what it holds (up to $10,000).
- Kill a gang's men and it gets angry: angry gangs send drive-bys, a car of their men that
  comes after you. "Truce with the &lt;gang&gt;" ($10,000) buys 2 game days of peace from it;
  killing one of its men breaks the truce.
- Take every zone a gang holds and its boss comes for one of your corners with his men.
  Kill him and that gang is finished: no more zones, attacks or drive-bys from it.
- Lock on to one of your crew and press Triangle / Y: hire him as a bodyguard ($3,000,
  then $1,000 a day, up to five), give the crew drugs, collect, or swap him for somebody else.
- "Buy a tip on a dealer" ($2,000) marks a dealer on your map: rob him at gunpoint, or kill
  and loot him.


Controls
--------
Controller (on a DualSense LB is L1, A is X, B is O, X is Square):
```
  TRAP icon on the phone's home screen    open the app    B   close it
  D-pad                       up / down, previous / next page
  A                           do what the row says
  hold LB + A / LB + B        take / ignore a text or call; at the drop-off: hand over / cancel
  hold LB + X                 book it for later
  Left trigger + Triangle / Y sell to the customer you are locked on to; the Plug's menu;
                              your crew's menu; "Offer a sample"
  Triangle / Y at a drug lab  its list
  Triangle / Y on gear or a plant pot   cook there / plant, water, feed, harvest
  while placing               walk it there; D-pad pushes it, LT / RT turn it;
                              A / X puts it down, B / O cancels
  In the game's lists         D-pad up / down, A picks, B goes back
```

The controller works with the game window in the background too (click off it and keep
playing with the pad); keyboard keys only while the game window is in front.

Keyboard:
```
  O           close the app                        Ctrl+O   start / stop dealing
  Space       put a piece of gear or a pot down     O   take it back
  I / K       up / down                            J / L    previous / next page
  U           do what the row says; at the Plug: his menu
  Y / N       take / ignore a text; hand over / cancel
  H           book the text for later
```

Test menu: F3, or hold LB and press D-pad down. It gives drugs and cooking items (first row,
last line "Cooking items": 5 of every supply and all the gear), raises your name, forces a
stick-up and so on. It is for trying things out; switch it off with  admin = false  at the
top of scripts\\drug_dealer.luau if you want to play straight.


Known problems (this version)
-----------------------------
- Cooking and growing are new. A piece of gear or a pot whose model changed while the game
  ran may not show until the game is started anew. Where the Cook stands has not been
  checked by eye everywhere around the lab.
- The Plug's phone contact rings and his words come in the help box: the game shows no call
  screen for him, and callers have no voices.
- Drive-bys are new ground: the mod's people have never driven or fought from a car before.
  If they do not drive, they get out and come at you on foot.
- Guns of the mod's own people are little tested. Robbers, rival crews, guards and
  bodyguards are given a police pistol when a fight starts; it can come late or not at all.
- A gang zone's map marker has no name of its own (the game takes no new names from a
  script). The app's TURF WARS page says which gang holds which zone and how far it is.
- Phase 4 (zones for good, protection money, upgrades, truces, drive-bys, bosses) has been
  tested outside the game only.
- The helper plugin is loaded when the game starts: after installing, start the game anew.


Settings
--------
Every script in scripts starts with a CONFIG block: keys, prices, chances, timings.
Open the file in Notepad, change a number, save: scripts reload while the game runs.
The turf's settings are in scripts\\lib\\drug_turf.luau: after saving it, save
drug_dropoff.luau too (it loads the turf), or start the game anew.
Cooking is in drug_cook.luau, growing in drug_grow.luau (grow_minutes, base_ounces,
care_ounces, max_pots).
All the rules and numbers are written out in docs\\DETAILS.txt.

Your progress
-------------
Saved by VISE in the VODKA folder's scripts\\.data, the drug_\*.json files. Installing again
keeps it. This download holds nobody's progress: a fresh install starts from nothing.


Uninstall
---------
Close the game. In the VODKA folder delete scripts\\drug_\*.luau, scripts\\drug_\*.png,
scripts\\drug_sounds, scripts\\lib\\drug_turf.luau, scripts\\lib\\drug_spot.luau and
plugins\\drug-inv.asi (and mods\\ViseLoader.dll if nothing else needs it). Your progress
stays in scripts\\.data; to start over, also delete the drug_\*.json files there.


If nothing shows in the game
----------------------------
Look at vise.log in the VODKA folder after starting the game.
- The file is old or missing: VISE itself is not running. Install VISE again, and check
  mods\\ViseLoader.dll is there.
- No "drug_dealer: loaded" line: VISE is older than 0.5.0, or vise.ini's max_scripts or
  max_source_bytes is too low (see INSTALL, step 3).
- "the overlay is off": enable_overlay = true is missing from vise.ini.
- The controller stops working and VODKA's log names a "VISE Virtual Controller": move
  plugins\\vise-mnk.asi out of the VODKA folder.
- The app shows but no customer, cash or item ever arrives: plugins\\drug-inv.asi is
  missing, or the game is not build 1.0.2.1.
- No TRAP icon on the phone: Triangle / Y with the phone out opens the app instead (O on
  the keyboard).
- A piece of cook gear or a plant pot you have just changed does not show: start the game
  anew; models swapped while it runs may not draw until then.


What is in this folder
----------------------
```
  README.txt                    this file
  LICENSE.txt                   what you may and may not do with the mod
  CHANGELOG.txt                 what changed in each version
  docs\DETAILS.txt              every rule and number, at length
  COPY INTO YOUR VODKA FOLDER\  the mod itself:
    scripts\                    the 11 scripts (drug_*.luau), the phone pictures and sounds,
                                and lib\ (the turf and meeting-spot modules)
    plugins\drug-inv.asi        the helper plugin (items, cash, people, props, the controller)
    mods\ViseLoader.dll         starts VISE when another loader has taken its place
  tools\ViseLoader.source.c     the loader's source
```

A fan-made mod, not made or endorsed by the game's publisher. Use it at your own risk and
keep a copy of your save.
