![Mankind Continues](images/mankind-continues.jpg)

# Mankind Continues

**A modmod of Rise of Mankind: A New Dawn for Civilization IV: Beyond the Sword**

A New Dawn (AND) has not had an update since 2023. I kept playing it, kept fixing what bothered me, and ported the parts of Chronicles of Mankind (CoM) I liked best. The result is Mankind Continues, built on the last AND version (SVN r1096) with the AND team's permission.

It keeps AND's pace and scale. It brings in CoM's religion system, music and movies, fixes a long list of bugs, makes the AI's economic and war decisions sounder, and adds a few new features. It installs as its own mod, next to any A New Dawn you already have.

## Download

**[Download the latest version](../../releases/latest)** from the Releases page: `MankindContinues-1.0-Setup.exe` (1.83 GB).

## Installation

Requires **Civilization IV: Beyond the Sword, patched to 3.19** (Steam, retail or Complete edition), on Windows.

1. Close Civilization IV and run `MankindContinues-1.0-Setup.exe`.
2. Setup finds your Beyond the Sword folder. If it doesn't, choose the folder that contains `Civ4BeyondSword.exe`. The mod goes into `Mods\Mankind Continues`; A New Dawn is not touched.
3. Choose your shortcuts:
   - **Mankind Continues** starts the mod.
   - **Continue last game** starts the mod and loads your most recent Mankind Continues save.
   - A Start Menu folder with both, the version history and the uninstaller.
4. Or start Civ4 and choose **Advanced > Load a Mod > Mankind Continues**.

Start a new game: saves from A New Dawn open in A New Dawn.

Windows may warn that the installer is from an unknown publisher, because it isn't signed. Choose **More info**, then **Run anyway**.

To make your own shortcut, use `Civ4BeyondSword.exe "mod=\Mankind Continues"`, written exactly like that. Other forms fail with the Steam version.

To remove the mod, use Windows' **Installed apps** list or the Uninstall shortcut. Your saved games are kept.

## What's new

### Religion (from Chronicles of Mankind)
- Religions are founded by Great Prophets or at geographic sites instead of by being first to a tech. The founding city becomes the holy city.
- Sanctuaries, holy warriors and 22 new religious wonders. Religious wonders stay one per world but don't count toward the wonder limit.
- New resource, the Holy Site. Great Prophets can plant it, and some events create it.
- Knights Templar replace the Crusader. Spiritual leaders' early units start with the Devout promotion.
- The Alhambra's holy war works: civs that share your state religion may join a war against whoever attacks you, and you are asked whether to join.
- Prophets civic: every city gets 1 free Priest per 3 population.
- Temple of Sobek: a seventh Egyptian Mythology god temple, for cities near marsh.

### Sound, movies and art
- CoM's per-era music, swamp, marsh and storm ambience, and a longer main menu theme.
- Voiced quotes for 165 techs, with the on-screen texts matched to the spoken ones.
- 75 new movies for wonders, projects and corporations that had none.
- 272 pictures for random events.
- A new loading screen and main menu title.
- New icons for the religious wonders and the Egyptian god temples. Missing farm, unit and button art fixed.

### Cities and diplomacy
- **Demolish and Abandon buttons** in the city screen, no longer only in cheat mode. Demolishing refunds 20% of the cost. Abandoning lets you choose between a forced migration (one Settler) and letting the people drift to your nearby cities.
- **Release a capitulated vassal** from the Foreign Advisor. The freed civ is grateful and signs peace. Attack them within 50 turns and everyone remembers your treachery.
- A captured city that comes out of revolt asks what to build.
- A popup when a foreign city joins you peacefully, and election results that name the winner.

### Workers, routes and terrain
- Your automated workers prefer highways to railroads (except on quarries and similar tiles, where the railroad gives a hammer). AI civs choose routes by real travel speed.
- Sea tunnels work again with "Hide Obsolete Worker Actions" on, and the Civilopedia gives the right requirements.
- "Automated Workers Leave Old Improvements" really leaves them alone.
- Wetland Reserve: a Forest Preserve for swamps.
- Nomad leaders keep their Jungle Camps; they no longer turn into Forest Preserves.

### Combat and espionage
- Ranged bombardment by ships and other non-siege units does damage (at most 10% of health per turn, never kills). The AI uses it to soften defenders before it attacks.
- A spy that escapes after a mission goes to your nearest Security Bureau city or nearest safe city, not back to the capital across the map.
- Fixed a crash when a unit led by a Great General died in a stack attack.

### Events
- Event gold grows gently with your economy, so late-game events still matter without paying thousands.
- Cyclone and Monsoon events work. Dock Workers Strike, The Goths and 13 other broken events are fixed.
- Events that switch civics have a "View Civics" button, and long event popups scroll.

### Smarter AI
- Civic changes: in test games the AI expected +63% from its civic changes and got about +10%, so it paid anarchy for nothing. It now changes civics less often and better, and can wait for a Golden Age to switch for free.
- Settlers that are already built go and found their city instead of waiting idle whenever money is tight.
- Better city sites: the "near the heart of the empire" bonus measures distance to the capital as intended.
- The AI no longer plans overseas invasions it has no transports for.
- Each change was measured in AI-only test games. Most can be switched off in `A_New_Dawn_GlobalDefines.xml`.

### Interface
- The building hover ("Actual" production, commerce, happiness and health) is accurate. A Food Processing Plant used to show -11 food when it really gave +11.
- City screen build filters find every building that gives that output.
- Build buttons react to the mouse properly.

### Translations
All of the modmod's own texts, the CoM religion texts and the Civilopedia articles it adds are in 17 languages: French, German, Italian, Spanish, Polish, Russian, Korean, Simplified Chinese, Ukrainian, Japanese, Hungarian, Brazilian and European Portuguese, Czech, Turkish, Finnish and Catalan. They are machine translations; corrections from native speakers are very welcome.

The full list of changes (over 100 entries) is in `versionhistory.txt` in the mod folder.

## Known issues

- Leave the **Choose Religion** and **Limited Religions** game options off. They conflict with the new founding rules.
- Vassal release texts are English only.
- Korean, Chinese and Japanese players need an Asian-font version of `Civ4BeyondSword.exe`. A New Dawn's launcher had a patcher for this; it is not part of this release.

## Feedback

Bug reports and suggestions are welcome in the CivFanatics thread or as an [issue](../../issues) here. Please say which version you play, and attach a save if you can.

## Credits

- **Zappara** for Rise of Mankind, and **Afforess and the whole A New Dawn team** for A New Dawn, which all of this is built on, and for permission to release it.
- **The Chronicles of Mankind team** for the religion system, music, sounds, movies and event art.
- Everyone whose work AND already included: BUG, BBAI, RevolutionDCM and the many modders listed in AND's `Docs` folder.

Civilization IV is a trademark of Take-Two Interactive Software. This is an unofficial fan mod.
