<p align="center">
  <img src="media/icon.png" width="128" alt="Tortuga pirate ship icon">
</p>

<h1 align="center">Tortuga</h1>

<p align="center">
  A pirate adventure inspired by <em>Sid Meier's Pirates!</em> — sail, trade, fight and plunder the Caribbean, alone or with friends.
</p>

<p align="center">
  <a href="https://github.com/dnldxn/tortuga-releases/releases/latest"><img src="https://img.shields.io/github/v/release/dnldxn/tortuga-releases?label=latest%20build&color=b8860b" alt="Latest build"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-2f6f9f" alt="Windows, macOS, Linux">
  <img src="https://img.shields.io/badge/engine-Godot%204.7-478cbf" alt="Godot 4.7">
  <img src="https://img.shields.io/badge/status-test%20builds-8a6d3b" alt="Test builds">
</p>

<p align="center">
  <img src="media/sailing.jpg" width="100%" alt="The War Galleon under full sail off Tortuga, with the town and its palm-lined beach behind">
</p>

## Overview

Tortuga is an open-ended pirate adventure in the spirit of the 2004 *Pirates!*: you are a captain in the Caribbean of the 1660s, free to trade, privateer, hunt rivals, chase treasure and build a career however you like. It plays fully **offline**, and the same campaign also runs as a **shared world** on a dedicated server where up to four captains sail, cooperate and compete in one Caribbean.

The game is built in Godot 4.7 by a solo developer with AI assistance. The source is private; this repository publishes the **test builds**. Expect rough edges, and expect a new campaign to be required between some versions.

## Goals

- **Keep the spirit of *Pirates!*** — a captain's life of short adventures inside a longer career, with readable tactical choices and consequences that connect everything.
- **Classic, modernized** — overhead sailing, top-down naval battles, light swashbuckling tone and modern usability.
- **Fast, small, quick to load** — responsive controls, smooth frame pacing, a tiny download and short waits to the action, on modest hardware.
- **Offline and shared** — a complete single-player game, plus a small-group shared campaign for independent captains.
- **Signature activities, one at a time** — deck fights and treasure hunting are in; other classic minigames are judged on their merits.

## Latest additions

[**v0.51**](https://github.com/dnldxn/tortuga-releases/releases/tag/v0.51) takes the deck fight into every campaign and opens the Shipyard's doors.

- **Board for a deck fight.** Grappling an enemy ship now starts a deck fight, offline and in shared campaigns. Lead your boarders across the gangways with cutlass and pistol while musketeers fire from the raised decks. The old sword duel stays in **Practice → Swordplay**.
- **Buy ships.** Shipyards now sell ships outright. Bigger ports stock bigger hulls, all the way up to a 20,000-gold War Galleon in the great cities. Your old ship joins your fleet as an escort when there is room.
- **Plot a course.** Pick a destination on the chart and an on-screen guide points the way until you arrive.
- **New ships and scenery.** Fresh models for the War Galleon, Sloop and Barque, with wind-filled headsails and refined coasts.
- **Battle and sailing changes.** Running straight downwind is now the fastest course. Cannon shots fly a little slower, so you can watch a volley land. An enemy captain can break off a boarding fight only once per battle.
- **The Windward Wager** counts down before the start gun, and new captains begin with 100 gold.

## What you can do today

| | |
|---|---|
| **Sail & explore** | A 3D Caribbean with wind and tacking, 40 ports across four nations, and a zoomable chart that reveals coasts, landmarks and settlements as you explore. Pick a destination on the chart and follow the guide there. Hail passing ships, watch working boats and wildlife along the coast, and visit the hand-made Havana and Tortuga waterfronts. |
| **Fight** | Naval battles with eight hull types and round, chain and grape shot. Line up your broadsides, outmanoeuvre enemy captains, then board and lead your crew in a 3D deck fight with cutlass and pistol, or escape a losing fight and risk pursuit. Join fights between computer ships. In Practice, try a fortified harbour assault or a one-on-one sword duel. |
| **Trade & plunder** | Buy low and sell high across port markets with a price book, capture prizes, keep ships as escorts, guard convoys from raiders, salvage wreckage, intercept the Spanish treasure fleet and hunt named rivals in their home waters. |
| **Go ashore** | Land a party, follow treasure maps and dig up buried gold. Gather provisions at supply stops, salvage cargo, search camps, rescue castaways and pick up bottles with map scraps. |
| **Run a crew** | Hire in taverns, keep your crew fed and paid, manage morale and wages, and inspect your hold and fleet from the captain’s quarters at sea. Buy, repair, refit and store ships in port. |
| **Build a career** | Follow a personal storyline with chapters, rivals, branching choices and an ambition to work toward. Take commissions and contracts, improve skills, earn titles, retire and pass command to the next generation. The Journal keeps your tale, jobs and treasure maps together. |
| **Play together** | Sail offline or join a persistent shared world on a dedicated server for up to four captains, with a shared pause and server-side saving. |

## Screenshots

Captured in the current development build (v0.51) on macOS. The player commands a War Galleon throughout.

<table>
  <tr>
    <td colspan="2"><img src="media/battle.jpg" alt="The War Galleon and a frigate trading broadsides, with smoke and cannonballs crossing the water"><br><sub>Broadside for broadside with a frigate, one zoom step from the closest view.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/deck-fight.jpg" alt="The War Galleon’s captain fighting through a crowd of red-coated defenders while musketeers fire from the quarterdeck"><br><sub>Lead the boarders across the enemy deck. Watch for the musketeers on the quarterdeck.</sub></td>
    <td width="50%"><img src="media/harbour.jpg" alt="The War Galleon under fire from batteries on a fortified shoreline"><br><sub>Trade broadsides with the shore batteries before storming the quay.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/sea-fight.jpg" alt="The War Galleon sailing toward two ships already fighting off Havana"><br><sub>A pirate has caught a merchant off Havana. Sail in and pick a side.</sub></td>
    <td width="50%"><img src="media/race.jpg" alt="The War Galleon between two packet boats at the start of the Windward Wager, with the countdown on screen"><br><sub>Three seconds to the gun. Beat two packet boats around three headlands for the purse.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/treasure.jpg" alt="A landing party lifting a chest of gold from a pit, with the War Galleon anchored offshore"><br><sub>Follow the map ashore, dig, and haul up a chest of gold.</sub></td>
    <td width="50%"><img src="media/shipyard.jpg" alt="The Havana shipyard showing the War Galleon and the ships for sale"><br><sub>Big ports sell every hull, from a 450-gold pinnace to the War Galleon herself.</sub></td>
  </tr>
</table>

## Download

Grab the latest build from [Releases](https://github.com/dnldxn/tortuga-releases/releases/latest), unpack it and run it. The v0.51 desktop downloads include the engine.

| Platform | File | Download |
|---|---|---:|
| Windows | [Tortuga-0.51-windows.zip](https://github.com/dnldxn/tortuga-releases/releases/download/v0.51/Tortuga-0.51-windows.zip) | 101 MiB |
| macOS | [Tortuga-0.51-macos.zip](https://github.com/dnldxn/tortuga-releases/releases/download/v0.51/Tortuga-0.51-macos.zip) | 112 MiB |
| Linux (x86_64) | [Tortuga-0.51-linux.tar.gz](https://github.com/dnldxn/tortuga-releases/releases/download/v0.51/Tortuga-0.51-linux.tar.gz) | 97 MiB |
| Dedicated server (linux-arm64) | [tortuga-server-linux-arm64.tar.gz](https://github.com/dnldxn/tortuga-releases/releases/download/v0.51/tortuga-server-linux-arm64.tar.gz) | 13 MiB |

On Linux, unpack the archive into the folder where you want to keep the game, then run `bash install-desktop.sh` to add Tortuga and its icon to your applications menu. Run the installer again if you move that folder.

The game updates itself: **Check for updates** in the main menu downloads and verifies the newer pack, then restarts. When possible, only changed game packs are downloaded. The `.pck` files and `update.json` on each release are for that updater. Clients and servers must run the same version to play together.

**Campaigns carry over from v0.46 onward.** Saves from v0.45 and earlier need a new campaign.

## Feedback

These are test builds, so saves from older versions may be refused and a fresh campaign asked for; the release notes say when. Found a bug or have an idea? [Open an issue](https://github.com/dnldxn/tortuga-releases/issues).
