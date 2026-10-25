# Combat and Enemies

## How it works

Combat is turn-based. You act, then the enemy counterattacks. Wrong keys, empty quick slots and skills you can't afford don't take a turn.

| Action | Key | Effect |
|---|---|---|
| Main weapon attack | Q | Damage based on your weapon's power. Can crit |
| Barricade | E | Halves this counterattack, boss learning index −4 |
| Jam | R | Spends 2 RAM to reset the enemy's analysis (learning index) |
| Sidearm | F | Only with the dead Neo Arc AI's sidearm. 2 RAM, breaks after two uses |
| Signature skill | Z / C | Your class's signature skills, after awakening |
| Support skill | V / B / N | Act 2. Your equipped support skills |
| Switch target | T | Change which machine you attack when fighting several |
| Tactical retreat | X | Escape based on DEX. Failing costs you a hit |
| Consumable | I, 1 ~ 0 | Use medicine, food or water (one turn, the enemy counterattacks) |

In Act 2, E and R become common skill slots, so you can swap Barricade and Jam for other common skills. See [Growth and Classes](Growth-and-Classes#skill-slots-act-2).

- Enemy actions are announced ahead of time in the combat log as [SENSOR] lines.
- An enemy that escaped keeps its remaining HP the next time you meet it.
- Winning a fight has a 30% chance of gear, and some enemies drop food or water.
- Trait tiers add actions such as ambush, execution, counterattack, turret support fire and decoy signals. See [Growth and Classes](Growth-and-Classes#trait-tiers).

## Act 1 enemies

| Enemy | Description | Behavior | Alert |
|---|---|---|---|
| Corrupted Scav Drone | The most common basic enemy | Raises armor plates every 3 turns. Attacks on the turn after only do 35%, so that turn is better spent on a barricade or healing | +10 |
| Bio Hound | A mutant mechanical beast. Fast and painful | After counterattacking, 30% chance to bite again for half damage | +20 |
| Starving Feral Pack | Low HP, but bites as a pack | Weakens as the pack thins. Its attack drops by up to 45% as its HP falls | +5 |
| Neo Ark Sweeper Squad | Appears at alert 60+. Tough and painful, but gives 25 extra scrap and drops gear 50% of the time | Calls for reinforcements right away. If you don't cut the signal with Jam within 3 turns, it gains 40% of its max HP and its attack becomes ×1.25 | +5 |

Regular enemies get stronger every turn until turn 20. The growth depends on difficulty (Easy +1% per turn, Normal +2%, Hard +3.5%).

## Act 2 enemies

| Enemy | Behavior | Weak trait |
|---|---|---|
| Directorate Agent | Steals RAM every 2 turns and gets stronger the more it steals. Resistant to jamming, so Jam doesn't stop its counterattack | Kinetic |
| Wall Sentry Turret | Tough. Fires a heavy shot the turn after it announces its aim. It can't move, so retreating is always safe | Scrap |
| Resistance Raider | Drops supplies and flees when badly hurt | Cyber |
| Grafted Beast | The highest HP and attack | Scrap |
| Smuggler Drone Swarm | 2–3 units fire separately. Each unit has its own HP bar; press T to switch targets | Cyber |

Act 1 enemies also appear depending on the zone, and Act 2 enemies mix in deep in the farming fields.

### Enemy levels

Act 2 enemies have hidden levels. They are fixed per zone and rise from the outer zone toward the wall. If your level and gear can't keep up, the wall side will drop you fast.

### Learning

Directorate enemies (Agent, Sentry Turret) and bosses learn moves you repeat. Resistance enemies don't.

- The bar under the enemy's HP and the stage text "Observing · Reading · Read" show how far it has read you.
- When the stage goes up you get a line about what the enemy does, plus warnings like "use the same move once more and it will read you."
- The more it reads you, the less damage you deal (down to 60% against regular enemies). Mix in other moves, or break it with Barricade, Jam or a support skill that blocks learning.

### Weak traits

Every Act 2 enemy has one weak trait. Each tier you have in that trait adds 12% damage against it and cuts the damage it deals you by 8%. Half that in boss fights.

### Barricade payback

With the Scrap trait, in Act 2 your barricade sends part of the blocked damage back (tiers 1–3: 25 · 40 · 60%). Blocking an announced heavy attack pays back a big chunk.

## Bosses

### Act 1: Scrab Collector

Entering the bunker brings up the boss prep screen. Use consumables and save there before going in.

| Rule | Details |
|---|---|
| Time limit | 15 turns. Go over and you lose. From Cyber tier 2, turns spent jamming don't count |
| Pattern learning | Repeating the same attack raises its learning index, cutting your damage by up to 50%. Break it with Barricade and Jam |
| Overload (phase 2) | Below half HP its attack becomes ×1.6 and its learning index rises by 5 |
| HP | Scales with your attack. Starting gear can't win |

After the boss you choose what to do with its power core, then meet a patrol unit once more outside the bunker (engage or evade). See [Story Flow](Story-Flow) for the full order.

- Don't just spam main weapon attacks; mix in a barricade or jam every two or three turns.
- Top up your HP before overload. Putting medicine in a quick slot lets you use it in one press.
- The boss's HP scales with your attack, but not without limit. The more you upgrade your main weapon, the easier it is to finish within the time limit.

### Act 2 bosses

Your choice at the end of the story decides which boss you face. Act 2 bosses are tuned around level 20; they learn, and they announce their big attacks ahead of time. When you see the warning, use a blocking skill.

## Going down

- **Act 1**: game over. You get an ending name based on what took you down, and you can continue from your last save.
- **Act 2**: you restart from your last save. Save often.
- **Inside a farming field**: you lose 30% of your scrap and some consumables, and come to outside the gate with 10% HP.
