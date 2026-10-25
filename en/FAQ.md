# FAQ

## Progress

**How do I save?**
Press F5 on the map, or open the quit menu with Esc and choose "save and quit". You can also save on the Act 1 boss prep screen and from Act 2 outpost and hideout menus. There's one save file: `stigma_save.json` in the game folder.

**Where's loading?**
"Synchronize Recovery" on the title screen.

**What happens when I die?**
In Act 1 it's game over: you see the ending name and play time, then the game ends, and you can continue from your last save. In Act 2 you go straight back to your last save.

**How long is a run?**
Act 1 takes about 90 minutes. Act 2 is longer. The game tracks your play time and shows it on the ending and game over screens. Time with no input for over 5 minutes isn't counted.

**I want to collect the endings again from scratch.**
Delete `endings.json` in the game folder while the game is closed. Your save isn't affected.

## Act 1

**I can't beat the boss no matter what.**
The boss's HP scales with your attack, but your win rate still goes up as you get stronger. Open Vulkan Gates' forge and upgrade your main weapon, and in the fight mix barricades and jams between attacks to break its pattern learning. See [Combat and Enemies](Combat-and-Enemies#act-1-scrab-collector).

**I can't find Vulkan Gates.**
He's somewhere different every run, but always in ruins not far from the start. After 12 turns, a smell of molten metal tells you his direction and distance in turns, and he shows up faintly on the sensor and the map.

**My alert is too high.**
Moving or searching without fighting lowers it by 3 every turn. Once it drops below 60, the Sweeper Squad stops cutting in.

## Act 2

**There's no "Start Act 2" on the title screen.**
It appears after you clear Act 1. A run that ended in game over doesn't count. Clearing creates `stigma_act1_clear.json`, and the menu appears when that file exists.

**I'm leveling slowly.**
Jobs give the most experience. Take a job from an outpost's job board, meet the goal, then report back where you took it to get the experience.

**I keep going down on the wall side.**
Act 2 enemies have levels per zone, and the wall side is highest. Build up your level and gear in the outer zone and the farming fields first. If your reputation leans toward the other faction, you also take more damage on its ground.

**My damage keeps dropping.**
Directorate enemies learn moves you repeat. When the bar under the enemy's HP fills up, mix in other moves or break it with Barricade, Jam or a support skill that blocks learning.

**I can't get into an outpost.**
If your reputation leans far enough toward the other faction, that outpost turns hostile. See [Factions and Outposts](Factions-and-Outposts).

**I'm out of water and food, and out of scrap.**
Outposts hand out rations (once every 40 turns). Upgrading your hideout's water purifier and grow bed makes water and food pile up on their own.

**I split my stats wrong.**
On the level-up screen you can take back points you added this time with ←. Once confirmed, it can't be undone.

## Installation and errors

**Windows shows a "Windows protected your PC" window.**
The game isn't code-signed, so Windows warns you. Click "More info → Run anyway".

**Can I use dynamic narrative on macOS?**
Yes, in beta. It hasn't been tested on a real Mac, so please report any problems. If it doesn't work, the game falls back to scripted events.

**Does dynamic narrative work in English?**
Yes. You need to download the English model separately. See [Dynamic Narrative](Dynamic-Narrative).

**I got an error. How do I report it?**
Diagnostics accumulate in `diag/diag.log` in the game folder. It's a plain text file you can open in a text editor, and old entries are trimmed so it stays a few MB at most. Attaching it to a bug report helps track down the cause.
