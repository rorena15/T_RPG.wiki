# Growth and Classes

In Act 1, your choices build up traits, and after the boss those traits decide your class. From Act 2 you level up and split points between stats and skills.

## Stats

| Stat | Effect |
|---|---|
| VIT (vitality) | Max HP, base defense, slower hunger and thirst |
| INT (intellect) | Cyberdeck RAM (Jam, skills that use RAM) |
| DEX (dexterity) | Crit chance, evasion, retreat success |

Stats are fixed in Act 1; in Act 2 you assign them yourself.

## Traits

Choices in story sessions and choice events add to one of three traits.

| Trait | Approach | Example (first story session) |
|---|---|---|
| Kinetic | Force your way through | Shove the armor plate aside and rip the pipe out |
| Scrap | Take apart, fix, reuse | Carefully strip the copper wire and heat-sink wiring |
| Cyber | Hacking and data | Plug your cyberdeck into the panel and inject a backdoor |

### Trait tiers

Each time a trait reaches 2, 4 or 6 it goes up a tier and unlocks something you can do. A notice appears on screen and the Navigation Log records it.

| Trait | Tier 1 (2) | Tier 2 (4) | Tier 3 (6) |
|---|---|---|---|
| Kinetic | **Ambush**: no counterattack on the first attack of a new encounter. Main weapon damage +2% | **Execute**: finishes a regular enemy below 25% HP in one hit. Damage +4% | **Counter**: 25% chance to hit back when a regular enemy hits you. Damage +6% |
| Scrap | **Salvage**: scrap from the wreck after winning a regular fight. Scrap gain +25% | **Turret**: a turret you fixed while salvaging gives support fire in the next fight (bosses included). Barricade blocks 65%. Scrap +50% | **Repair**: recover 3% of max HP every turn in combat. Scrap +75% |
| Cyber | **Sensor**: see enemy signals at neighboring locations on the map. Jam costs 1 RAM instead of 2 | A jammed enemy can't counterattack that turn and takes 30% more from your next main weapon attack. In boss fights that turn doesn't count toward the time limit | **Decoy signal**: spend 1 RAM to avoid a fight right before an encounter. +1 RAM when you win (max 8); the boss's learning index rises less |

- Scrap gain applies to searching, dismantling gear and combat rewards.
- In Act 2, your barricade sends 25 · 40 · 60% of the blocked damage back depending on your Scrap tier. Blocking an announced heavy attack pays back even more.
- Pour everything into one trait to reach its high tiers, or spread out to reach the low tiers of several.

## Awakened classes

After the Act 1 boss, what you do with its power core adds 3 to one trait, and the totals decide your class. You can see your trait values as a bar chart on the action log analysis screen at the ending.

| Core choice | Trait added |
|---|---|
| Overload the core and implant it into your chassis | Kinetic +3 |
| Wire the rare earths straight into the generator | Scrap +3 |
| Force-port the Neo Arc encryption chip to your cyberdeck | Cyber +3 |

| Class | Style | Condition |
|---|---|---|
| Combat Force | High-firepower close combat | Kinetic is highest |
| Mechanical Tech | Defense, repair, resource use | Scrap is highest |
| Net Force | RAM hacking, debuffs | Cyber is highest |
| [REDACTED] | **** | **** |

Your awakened class is saved under "Awakening records" in the ending records. In Act 1, the only fight where you can use class skills is the perimeter encounter right after the boss; you really start using them in Act 2.

## Act 2: stat respec

When Act 2 starts, your Act 1 stats are refunded and you split them again between VIT, INT and DEX. The stat matching your highest Act 1 trait gets +5.

| Highest Act 1 trait | Bonus |
|---|---|
| Kinetic | VIT +5 |
| Scrap | DEX +5 |
| Cyber | INT +5 |

## Act 2: levels and points

- You earn experience from winning fights, story sessions, landmarks and jobs. Jobs give the most. The level cap is 30.
- Each level up gives stat points (AP) and skill points (SP). The level-up screen opens when you return to the map; choose "Later" to keep the points. Spend leftover points from "Spend points" in the skill window (K).
- The higher a skill's level, the more SP the next level costs. Each skill has a level cap that rises with its linked stat.

## Signature skills

Each class has two signature skills, used with Z (slot 1) and C (slot 2) in combat.

- **Skill 1** blends three effects according to your VIT·INT·DEX split. Stack one stat and its effect gets stronger; spread evenly and all three apply.
- **Skill 2** gets stronger the more evenly you raise its two stats (fusion). If the two stats are far apart, only the base effect remains.

The skill window (K) shows bars for how strongly each effect applies with your current stats.

| Class | Skill | Cost | Effect |
|---|---|---|---|
| Combat Force | Overclock | 10% of current HP | Attack and defense up for 3 turns. VIT regenerates every turn, INT stacks damage each hit this fight, DEX cuts off counterattacks when you hit |
| Combat Force | Bio Reap | 2 RAM | For the whole fight, every hit lowers the enemy's attack. With VIT and DEX even, part of your damage heals you and winning restores hunger and thirst |
| Mechanical Tech | Sentry Infra | 25 scrap | Turret support fire for 3 turns. INT strengthens the turret and can freeze enemies, VIT repairs you as you fight, DEX gives safe retreats and scrap |
| Mechanical Tech | Signal Trace | Always on while equipped | Finds hidden resources on empty searches. With INT and DEX even, you can dodge encounters ahead of time and your first attack in a fight crits harder |
| Net Force | Grid Intrude | 1 RAM | While equipped, RAM skills cost 1 less. Using it powers up your next attack. INT hits every enemy, VIT blocks RAM theft, DEX gives scrap and safe retreats while jamming |
| Net Force | Protocol Glitch | 2 RAM | Enemy attacks miss for 3 turns. With INT and VIT even, the enemy hits itself, or with several machines, they hit each other |
| [REDACTED] | **** | **** | **** |

Pressing a skill you can't afford, or an always-on skill, doesn't take a turn.

## Skill slots (Act 2)

Combat has 7 skill slots. Pick a slot in the skill window (K) to swap in any skill you own.

| Slot | Count | Combat key | Contents |
|---|---|---|---|
| Signature | 2 | Z / C | Class signature skills |
| Support | 3 | V / B / N | Skills bought from outpost traders, job rewards |
| Common | 2 | E / R | Two of the common skills below |

### Common skills

| Skill | Effect |
|---|---|
| Barricade | Halve the damage you take this turn and slow the boss's learning |
| Jam | Spend RAM to scramble the enemy's control (stronger with the Cyber trait) |
| Scrap Grenade | 15 scrap. Instant damage equal to 60% of your main weapon |
| First Aid | Restore 12% of max HP. Once per fight |
| Smoke | Dodge the enemy's attack this turn, and your next retreat is safe. Once per fight |

### Support skills

Bought from outpost traders. The base price is 150 scrap and moves with your reputation. Starting Act 2 fresh gives you your class's two old signature skills as support skills.

| Skill | Cost | Effect | Sold at |
|---|---|---|---|
| Neural Acc | 1 RAM | Double crit chance on your next attack (max 75%) | Directorate |
| Code Compile | 1 RAM | Blocks boss pattern learning for the next 2 turns | Directorate |
| RAM Condenser | 10 scrap | +2 RAM | Directorate |
| Pulse Grenade | 2 RAM | Instant damage 200 + INT×10, boss learning index −3 | Directorate |
| Void Shift | 1 RAM | Your next retreat is guaranteed safe | Directorate |
| Data Siphon | 2 RAM | Enemy attack −30% this fight, +1 RAM every turn | Directorate |
| Ghost Protocol | 1 RAM | Blocks the counterattack this turn, next attack crit chance +30% | Directorate |
| Scrap Construct | 20 scrap | Damage taken −25% for 2 turns, blocks boss pattern learning | Directorate |
| Vital Pump | 15 scrap | Instant HP recovery (VIT based) | Resistance |
| Scrap Armor | 20 scrap | Damage from the next 2 hits −20% | Resistance |
| Junk Cannon | 25 scrap | Instant damage 300 + VIT×15, no counterattack | Resistance |
| Bioloop | 2 RAM | Hunger and thirst +5 on your next 2 attacks | Resistance |
| Kinetic Burst | 5% of current HP | Next attack deals DEX×20 extra damage | Resistance |
| Hydraulic Crush | 15% of current HP | Next attack ×1.8, ignores 50% of enemy defense | Resistance |
| Iron Body | 10 scrap | Damage from the next 3 hits −40% (more with high VIT) | Resistance |
| Overclock Repair | 10 scrap | Instant HP recovery (INT based), +1 RAM | Resistance |

Lean too far toward one faction and you can't enter the other's outpost, so buy the support skills you want early. See [Factions and Outposts](Factions-and-Outposts).
