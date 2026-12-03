# Corazones · Hearts — a Lifesteal server pack for Paper 26.2

[![Latest release](https://img.shields.io/github/v/release/MaxiKirCas/nextgame-hearts-lifesteal?label=release&color=D7263D)](https://github.com/MaxiKirCas/nextgame-hearts-lifesteal/releases/latest)
![Minecraft](https://img.shields.io/badge/Minecraft%20Java-26.2-62B47A)
![Paper](https://img.shields.io/badge/Paper-26.2%20build%20134-444444)
![Platform](https://img.shields.io/badge/installer-Windows%2011-0078D4?logo=windows&logoColor=white)
![Language](https://img.shields.io/badge/in--game%20texts-Spanish%20(Spain)-C60B1E)

A ready-to-run Minecraft server for **3 to 20 friends**, built around one rule: every player starts with **10 hearts**, steals one each time they kill another player and loses one when they die. Run out of hearts and you are eliminated until someone brings you back.

The pack, its installer and every in-game text are in Spanish (Spain). It is published by [NextGame](https://nextgamenavigator.com), a catalogue of tested resources for game servers.

> **NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

<p align="center">
  <img src="docs/01-plaza-aerea.jpg" width="49%" alt="The Hearts Plaza seen from above, with the CORAZONES title and the red heart on the floor">
  <img src="docs/08-corazon-robado.jpg" width="49%" alt="Chat message after a kill: one heart moves from the victim to the killer">
</p>

## How a round plays

| | |
| --- | --- |
| **Steal** | Killing another player moves one of their hearts to you. Steals are limited to one every 5 minutes, so nobody farms a friend. |
| **Lose** | Dying costs one heart. With zero hearts you are eliminated and your name goes to the **Hall of the Fallen** (*Salón de los Caídos*). |
| **Return** | An eliminated player comes back on their own after 24 hours, or sooner if a friend crafts a **Return Beacon** (*Baliza del Regreso*), pays one heart and defends it for 30 seconds. |
| **Fair fights** | No teleports, elytra or `/spawn` while in combat, and a player who disconnects mid-fight dies. |
| **Safe start** | 15 minutes of protection for every new player, and a 64-block safe zone around the spawn plaza. |

<p align="center">
  <img src="docs/02-salon-de-los-caidos.jpg" width="49%" alt="The Hall of the Fallen, with a gravestone for an eliminated player">
  <img src="docs/04-baliza-del-regreso.jpg" width="49%" alt="In-game sign explaining how the Return Beacon works">
</p>
<p align="center">
  <img src="docs/03-cinco-reglas.jpg" width="49%" alt="The five rules shown on a sign in the plaza">
  <img src="docs/07-combate-entre-jugadores.jpg" width="49%" alt="Two players fighting, with the hearts count above the opponent's name">
</p>

## What you get

- **The Hearts Plaza** (*Plaza de los Corazones*), built automatically in a new world by a data pack.
- **A welcome book** with the five rules, and the commands `/corazones`, `/caidos` and `/reglas`.
- **One screen of information**: your hearts in the sidebar and the player list sorted by hearts.
- **Owner tasks written down**: making yourself owner without OP, inviting friends through the whitelist and pre-generating the 2000 × 2000 world, each with the exact command and the reply you should see.

## Install it (Windows 11)

You need Windows 11 with 4 GB of free memory and 2.5 GB of disk, and an original copy of **Minecraft: Java Edition 26.2** for you and for every friend (the server checks accounts).

1. Download `Corazones-0.2.2.zip` from the [latest release](https://github.com/MaxiKirCas/nextgame-hearts-lifesteal/releases/latest) and unzip it into a short folder outside OneDrive, such as `C:\NextGame\`.
2. Double-click `Instalar.bat` and answer the five questions. Press Enter if you are unsure: the default is shown in brackets.
3. Read Mojang's EULA when the installer asks, and accept it yourself by typing the word it shows. The installer never accepts it for you.
4. Open `C:\NextGame\corazones` and double-click `Iniciar.bat`.
5. Join from Minecraft 26.2 with the address the installer shows (`localhost` on the same computer).

Close the server by typing `stop` in its window, not with the X. The owner's full guide is `docs\LEEME.md`, inside the ZIP.

## How the installer works

The ZIP carries only what NextGame wrote or changed: the installer, a checker, the configuration, the data pack, the documentation and two modified plugins. Everything else is downloaded from its official site during installation:

| Piece | Version | Source |
| --- | --- | --- |
| Paper | 26.2, build 134 | PaperMC |
| Java | Eclipse Temurin 25.0.4.1+1 | Adoptium on GitHub |
| LifeStealZ | 2.21.1-nextgame.1 | inside the ZIP (modified) |
| EssentialsC | 4.3.4-nextgame.1 | inside the ZIP (modified) |
| Simple Combat Log · Chunky · LuckPerms · PlaceholderAPI · TAB · VaultUnlocked · WorldEdit · WorldGuard | 1.20 · 1.5.3 · 5.5.71 · 2.12.3 · 6.2.0 · 2.20.3 · 7.4.6 · 7.0.19 | each project's official download |

- **Every download is pinned by hash.** `nextgame\manifiesto.json` lists the SHA-256 of each file; if one does not match, the installer stops and installs nothing.
- **A checker runs after the install** and verifies the result (12 of 12 checks passed in the release test).
- **Nothing is accepted on your behalf**: the EULA step needs your own input.
- About 144 MB are downloaded during installation, plus about 50 MB that Paper fetches from Mojang on the first start.

## Verify the download

```text
SHA-256  Corazones-0.2.2.zip
d2a7cbddb65a63375035e19e2bab358b60ac614619a9b1cbda0f0bdb8d014786
```

On Windows: `certutil -hashfile Corazones-0.2.2.zip SHA256`

## What has been tested, and what has not

Tested on 2026-11-13 on one Windows 11 computer, in the "just me" mode: the installer finished, the server started with `Iniciar.bat`, loaded the ten plugins and built the plaza. A heart steal and an elimination were recorded with two players.

Not verified yet:

- The "friends" and "internet" installer modes, and play over a network.
- A full session with real people, the 24-hour wait with a real clock, and the Return Beacon placed by hand.
- 20 players at once, and Bedrock players (this version does not include Bedrock support).
- Newer LuckPerms, WorldGuard and Chunky releases than the ones listed above.
- Players on Minecraft 26.3 cannot join: the server is 26.2.

## Licences and source code

The bundled plugins are released under GPL-3.0, LGPL-3.0, Apache-2.0 and MIT. Inside the ZIP, `docs\LICENCIAS` holds each licence text, `docs\FUENTES` links the source code of every plugin, and `docs\modificaciones` contains NextGame's patches to LifeStealZ and EssentialsC with a change notice.

## Releases

| Version | Date | Notes |
| --- | --- | --- |
| [v0.2.2](https://github.com/MaxiKirCas/nextgame-hearts-lifesteal/releases/tag/v0.2.2) | 2026-11-13 | Current. Final contact address inside the package. |
| [v0.2.1](https://github.com/MaxiKirCas/nextgame-hearts-lifesteal/releases/tag/v0.2.1) | 2026-11-13 | First public build. Superseded by v0.2.2. |

## Contact

NextGame · [nextgamenavigator.com](https://nextgamenavigator.com) · maxi@kramaru.es
