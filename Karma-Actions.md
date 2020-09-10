A Karma Action is a player driven action which will lead to changes to their Karma Score (And subsequently, their Karma Alignment).
In Karma Overload 1.0.0, there is 17 Karma Actions that are available.


| Karma Action  | Accepted Values |
| ------------- | ------------- |
| Passive  | Chance, amount, interval, permission, sound  |
| Friendly Mob Killing  | chance, amount, permission, sound  |
| Passive Mob Killing  | chance, amount, permission, sound  |
| Hostile Mob Killing  | chance, amount, permission, sound  |
| Player Hitting  | chance, amount, permission, sound  |
| Friendly Mob Hitting  | chance, amount, permission, sound  |
| Trading  | chance, amount, permission, sound  |
| Bartering  | chance, amount, permission, sound  |
| Taming  | chance, amount, permission, sound  |
| Feeding  | chance, amount, permission, sound  |
| Server Voting  | chance, amount, permission, sound  |
| Eating  | List of Materials, each with: chance, amount, permission, sound  |
| Block Placing  | List of Materials, each with: chance, amount, permission, sound  |
| Block Breaking  | List of Materials, each with: chance, amount, permission, sound  |
| Messaging  | List of Materials, each with: chance, amount, permission, sound  |
| Advancement  | Advancement location, chance, amount, permission, sound  |

Here you can read what each Karma Action consists of:
- **Passive**: The player gains/loses Karma just by playing in the server 
- **Friendly Mob Killing**: The player gains/loses Karma by killing friendly mobs (Wolves, horses, etc.)
- **Passive Mob Killing**: The player gains/loses Karma by killing passive mobs (Pigs, Sheep, etc.)
- **Hostile Mob Killing**: The player gains/loses Karma by killing hostile mobs (Zombies, Skeletons, etc.)
- **Player Hitting**: The player gains/loses Karma by hitting players
- **Friendly Mob Hitting**: The player gains/loses Karma by hitting friendly mobs
- **Trading**: The player gains/loses Karma by trading with villagers
- **Bartering**: The player gains/loses Karma by bartering with Piglins (1.16+)
- **Taming**: The player gains/loses Karma by taming mobs
- **Feeding**: The player gains/loses Karma by feeding mobs
- **Server Voting**: The player gains/loses Karma by voting the server (Requires NuVotifier)
- **Eating**: The player gains/loses Karma by eating a food
- **Block Placing**: The player gains/loses Karma by placing a block
- **Block Breaking**: The player gains/loses Karma by breaking a block
- **Messaging**: The player gains/loses Karma by sending a message containing specific words
- **Advancement**: The player gains/loses Karma by completing advancements

When adding a value to a Karma action, it should always follow this format: `<value name> = <value>.`
When a Karma Action has multiple values

| Karma Action  | Accepted Values |
| ------------- | ------------- |
| Passive  | Chance, amount, interval, permission, sound  |