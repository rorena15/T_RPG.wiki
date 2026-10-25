# Saves and Settings

## Saving and loading

| Item | Details |
|---|---|
| Save | F5 on the map, or open the quit menu with Esc and choose "save and quit". You can also save on the Act 1 boss prep screen and from Act 2 outpost and hideout menus |
| Load | "Synchronize Recovery" on the title screen |
| Save file | A single `stigma_save.json` in the game folder. Acts 1 and 2 share it |
| Act 1 clear record | Clearing Act 1 creates `stigma_act1_clear.json`, and "Start Act 2" on the title screen opens Act 2 from it. It stays even after you start Act 2 |

- On macOS, saves, settings and records live in `~/Library/Application Support/PROTOCOL_STIGMA`.
- In Act 2, going down sends you back to your last save. In Act 1 it's game over.
- There's only one save file, so saving in Act 2 overwrites your Act 1 save. The Act 1 clear record stays, so you can always use "Start Act 2" again.

## Options

Options are split into three groups. Change values with Enter or ←→.

| Group | Items |
|---|---|
| Sound | Master, music, ambience and SFX volume (5% steps), mute |
| Display | Fullscreen (F11 also toggles), text size (Normal · Large · Larger), screen shake, scene motion (Normal · Reduced) |
| Game | Language, text speed, combat speed (Normal · Fast · Instant), autosave (off · every 10 turns · every 5 turns), dynamic narrative, download additional data |

Ending records, the Archive and credits · licenses are also under Options.

- Text size applies to narration in the story column, choices and the combat log.
- Reduced scene motion stops the art's drift, fog and dust.
- Autosave writes to the same save as manual saving. With it on, the game also saves once right before the Act 1 boss fight. The default is every 10 turns.

Settings are saved in `settings.json` in the game folder. Dynamic narrative settings are covered separately in [Dynamic Narrative](Dynamic-Narrative).

## Records

| Record | Details |
|---|---|
| Navigation Log (J) | Your choices and events so far, each with its turn number |
| Play time | Accumulates in your save and shows on ending and game over screens. Time with no input for over 5 minutes isn't counted |
| Ending records | Endings you've seen and classes you've awakened, kept in `endings.json`, separate from your save ([Endings](Endings)) |
| Archive | Bestiary, scene stories and diary fragments you've collected. Kept across new games |
| Diagnostic log | A single `diag/diag.log` file in the game folder for tracking errors. You can open it in a text editor, and old entries are trimmed automatically. Attaching it to bug reports helps find the cause |
