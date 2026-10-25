# Exploration and Survival

## The map

The map is a network of locations connected by roads, and it is generated fresh for every new game. You can't visit every location in one run.

| | Act 1 | Act 2 |
|---|---|---|
| Setting | The junkyard at the edge of the Dead Zone (about 70 locations) | The Border Wall |
| Start | The scrapyard entrance at the southern end | Your hideout |
| Destination | The old underground bunker (only its direction comes through as a signal) | Places that open up as the story goes on |

- At first you only see your starting point and the locations right next to it. Arriving somewhere reveals the roads and locations connected to it.
- Tall landmarks and the border zone under the wall show up as "?" even through the fog.
- Each road takes a different number of turns (1–3). Each dot on a road is one turn; hunger and thirst drop every turn on the way, and you may run into enemies.
- Each road from where you stand (up to 4) gets one of W·A·S·D. Check the keys in the "connected roads" list or the sensor, or just click the list.
- Press M to open the full map you've seen so far.
- From Cyber tier 1, enemy signals at neighboring locations show up on the map.

### Finding the bunker (Act 1)

The bunker is not shown on the map. You only get its direction as a signal: rough compass directions when it's far, more precise as you get closer. It appears on the map once you reach a location connected to it.

## Zones and danger

The further you get from the start, the more dangerous it is and the more you find. The map is split into three zones, and each location's danger follows its zone. The sensor shows it as ticks in front of a location (one amber tick for medium, two red ticks for high), and so does the connected roads list.

| Danger | Encounter rate | Scrap from searching | Gear chance when searching | Gear tier | Enemy strength |
|---|---|---|---|---|---|
| Low | ×0.75 | ×0.8 | 10% | base | base |
| Medium | ×1.0 | ×1.0 | 15% | base | base |
| High | ×1.35 | ×1.5 | 25% | T3 and T2 more often | HP and attack ×1.2 |

In Act 2, each zone has different enemies.

| Act 2 zone | Common enemies | Whose ground |
|---|---|---|
| Outer (low) | Resistance Raider, Bio Hound, Starving Feral Pack | Resistance |
| Middle (medium) | Smuggler Drone Swarm, Resistance Raider, Directorate Agent | Neutral |
| Wall side (high) | Directorate Agent, Wall Sentry Turret, Grafted Beast | Directorate |

Act 2 enemies have levels per zone, so it's safer to level up before heading to the wall side. Whose ground it is matters for reputation effects ([Factions and Outposts](Factions-and-Outposts)).

## Survival stats

| Stat | Range | Notes |
|---|---|---|
| HP | depends on VIT (about 1,500 at the start of Act 1) | At 0 you go down. Act 1: game over. Act 2: back to your last save |
| Hunger | 0 – 100 | Drops every time you move or search. Drops slower with high VIT |
| Thirst | 0 – 100 | Drops a little faster than hunger |
| Alert | 0 – 100 | Rises when you fight, falls by 3 every turn |
| Scrap | 0 – | Gathered from searching, dismantling and fighting. Spent on trading, upgrades, repairs, some skills and hideout facilities |

If hunger or thirst is at 0, you lose 50 HP every turn.

### Alert levels

| Level | Alert | Effect |
|---|---|---|
| Safe | 0 – 39 | Encounters are rare |
| Caution | 40 – 69 | Encounters get frequent. Above 60, the Neo Ark Sweeper Squad starts showing up |
| Danger | 70 – 100 | Encounters are most frequent |

How much alert a fight adds depends on the enemy (drone 10, Bio Hound 20, Feral Pack 5, Sweeper Squad 5). Starting the Act 1 boss fight adds 40. In Act 2, the more you lean toward the Resistance, the more often the Sweeper Squad cuts in regardless of alert.

## Searching (F)

| Result | Chance | Notes |
|---|---|---|
| Trader | 8% | Buy consumables with scrap |
| Combat | depends on alert | You run into an enemy |
| Random event | 20% | Choice, outcome or special-item events |
| Empty search | 30% | The surroundings are logged. Sometimes you find a diary fragment |
| Loot | the rest | Scrap, food, water, medicine. Gear depending on danger |

- Each location can be searched 4–7 times. Once used up, it takes 8–14 turns before you can search it again.
- When you arrive at a location there's a 10% chance of meeting a wandering trader, separate from traders found by searching.
- With dynamic narrative on, the local AI narrates and judges random events and empty searches. See [Dynamic Narrative](Dynamic-Narrative).

### Locations you've searched many times

When you use up a location's searches and wait until you can search it again, it gains a "picked over" mark. The more marks, the more likely a search finds nothing (about 26% with one, about 41% with two). Moving on to new locations beats staying in one place.

## Farming fields (Act 2)

There are four gates on the edge of the Act 2 map. Reach a gate and you're asked whether to go in; come back to the gate inside the field and you're asked whether to leave. Each visit generates a new map, and the further from the gate you go (depth 0–3), the stronger the enemies and the better the rewards.

| Field | Mostly yields | Field material |
|---|---|---|
| Ruined Factory Zone | scrap, gear | factory alloy (hideout cot) |
| Pylon Forest | scrap, RAM | pylon electronics (job deliveries) |
| Radiation Swamp | gear, medicine (watch out for toxins) | swamp culture soil (hideout grow bed) |
| Smuggling Tunnels | water, food | tunnel water filter (hideout water purifier) |

- Each search has a 25% chance of finding that field's material.
- Act 2 enemies mix in at depth 2–3.
- If you go down inside a field, you lose 30% of your scrap and some consumables, and come to outside the gate with 10% HP.

## Your hideout and outposts (Act 2)

At your hideout, Act 2's starting point, you rest, save and build facilities that make water and food. At the two factions' outposts you take jobs, buy support skills and upgrade your weapon. See [Factions and Outposts](Factions-and-Outposts).

## Traders

| Item | Price (scrap) |
|---|---|
| Small Bandage Pack | 15 |
| Outdated Analgesic | 20 |
| Emergency Tourniquet | 45 |
| Military Hemostatic | 60 |
| Dry Protein Block | 12 |
| Murky Purified Pack | 12 |
| Mineral Supplement Water | 22 |
| Hydrated Combat Ration | 25 |

Traders at the Act 2 outposts sell the same consumables, with prices that move with your reputation.

## Sudden quests

These pop up now and then while searching. Meet the goal (number of searches, scrap, kills) before the deadline for a reward. Progress shows on the map screen.

## Random events

In scripted mode (dynamic narrative off) there are 21 events in Act 1 and 20 in Act 2. Choices in choice events add to your traits, and in Act 2 some choices move your reputation.

Act 1 events:

| Type | Events |
|---|---|
| Choice | Wounded Scavenger, Half-Operational Auto Turret, Dust-Covered Data Terminal, Drifting Cargo Container, Combat Drone Wreckage Pile, Anti-Personnel Mine Trap, Abandoned Scavenger Camp, Active Security Camera, Rusted Generator |
| Outcome | Abandoned Emergency Supply Box, Broken Vending Machine, Skeleton of a Pre-Era Soldier, Master AI Periodic Broadcast, Acid Rainfall, Encrypted Radio Frequency, Fallen Pre-Era Watchtower, Radioactive Toxic Pool, Survivors' Graffiti, Unidentified Signal, Half-Destroyed Drone Wreckage |
| Special item | Remains of a Dead Neo Ark AI (gives you a sidearm) |

## Story sessions

Entering a new location for the first time has a chance to open a story session. There are 7 in Act 1 and 8 in Act 2, and they come in order. See [Story Flow](Story-Flow).

## Navigation Log (J)

Your choices, fights and events so far, each with its turn number.
