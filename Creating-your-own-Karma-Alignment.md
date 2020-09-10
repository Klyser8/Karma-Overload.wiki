Karma Overload comes with 9 default Karma Alignments, which can be customized to your own liking.
However, in case you want to have your own alignments, you can delete the existing ones and create new ones from scratch to have more creative freedom.

## Creating the alignment.yml

To make a new alignment, you will need to go into the alignments folder (situated in the plugin's data folder) and create a new <alignment_name>.yml file. 

**In this tutorial the alignment file will be called good.yml, while the alignment itself will be "Good"**
You can pick any name you like, as this is just an example.

After having created the alignment file, there's lots left to do in order for Karma Overload to recognize it as a working alignment. In the file you will need to write the alignment's name, color, thresholds (high and low), the alignment's Karma limit, the amount of Karma a player loses/gains by killing someone of that alignment, and that alignment's Karma gain/loss repeat multipliers. We will go over what each of these do and how they work below.

## Setting up the alignment

After having created the alignment.yml, there is sections which you have to insert in the file in order for Karma Overload to create your new alignment.

<details>
  <summary>First Section</summary>

```YAML
Name: "name"
Color: "&?"
Kill Penalty: <amount>
Thresholds:
  Low: <amount>
  High: <amount>
Karma Gain Repeat Multiplier: <multiplier>
Karma Loss Repeat Multiplier: <multiplier>
Karma Limit:
  Amount: <amount>
```
</details>

We will need at least this information written like that, so that Karma Overload recognizes the file as an Alignment. Below is a table showing what to write for each key.

| YAML Key  | Accepted Value |
| ------------- | ------------- |
| Name  | Anything, as long as it is between quotes  |
| Color  | Either a color code (&c) or a hex color code (#f0f0f0)  |
| Kill Penalty  | Any decimal number  |
| Thresholds-Low  | Any integer - must be lower than Thresholds-High  |
| Thresholds-High  | Any integer - must be higher than Thresholds-Low  |
| Karma Gain Repeat Multiplier  | Any positive decimal number  |
| Karma Loss Repeat Multiplier  | Any positive decimal number  | 
| Karma Limit-Amount  | Any positive decimal number  |

Here you can read what each YAML key is used for:
- **Name**: Defines the alignment's name
- **Color**: Defines the alignment's color
- **Kill Penalty**: Defines how much Karma a player will gain/loser upon killing someone of this alignment
- **Thresholds-Low**: The lowest a player's Karma should be to retain this alignment.
- **Thresholds-High**: The highest a player's Karma needs should be to retain this alignment
- **Karma Gain Repeat Multiplier**: The amount to multiply to be gained Karma by if it is of the same source as the previous Karma gains have been.
- **Karma Loss Repeat Multiplier**: The amount to multiply to be lost Karma by if it is of the same source as the previous Karma losses have been.
- **Karma Limit-Amount**: How much a player of this alignment can gain/lose within a length of time (Specified in the config.yml)

<details>
  <summary>Example First Section</summary>

```YAML
Name: "Good"
Color: "&2"
Kill Penalty: -10.0
Thresholds:
  Low: 10000
  High: 19999
Karma Gain Repeat Multiplier: 1.0
Karma Loss Repeat Multiplier: 2.0
Karma Limit:
  Amount: 500.0
```
</details>

## Karma Actions & Karma Effects
The next thing an alignment file needs is the list of present Karma Actions & Effects for the alignment.
Karma Actions are necessary in order for players of this alignment to gain/lose Karma through gameplay. There is 17 Karma Actions and 7 Karma Effects available in Karma Overload 1.0.0.

<details>
  <summary>Second/Third section</summary>

```YAML
Actions:
  <ACTION_NAME>: <values..>
  <ACTION_NAME>: <values..>
  [...]

Effects:
  <EFFECT_NAME>: <values..>
  <EFFECT_NAME>: <values..>
  [...]
```
</details>

You can find a list of all possible Karma Actions to include in your alignment.yml here, and a list of all Karma Effects here.

<details>
  <summary>Example Second/Third section</summary>

```YAML
Actions:
  PASSIVE: chance = 1.0; amount = 5.0; interval = 600; permission = karma.action.passive
  PLAYER_HITTING: chance = 1.0; amount = -2.0; permission = karma.action.hitting.player
  TRADING: chance = 1.0; amount = 3.0; permission = karma.action.trading

Effects:
  EXP_MULTIPLIER: chance = 1.0; mult = 1.1; permission = karma.effect.exp_mult; sound = entity.experience_orb.pickup(1.0, 2.0)
  LOOT_GENERATION: chance = 0.5; mult = 1.25; permission = karma.effect.loot; sound = block.note_block.bell(1.0, 1.0)
```
</details>

## Karma Alignment Commands

This is the section in an alignment file which's purpose is to define what commands should be ran once a player reaches this alignment.
The commands will be ran by the console, and support a **_%player%_** placeholder.

**The commands should be written without a slash (/) in order to work!**

<details>
  <summary>Last Section</summary>

```YAML
Commands:
  - "<command>"
  - "<command>"
  [...]
```
</details>

It's important for the commands to be in between quotation marks, and preceded by a dash (-) symbol.

<details>
  <summary>Example Last Section</summary>

```YAML
Commands:
  - "say %player% is good"
  - "effect give %player% regeneration 30 2"
```
</details>

## Finished Alignment file

```YAML
Name: "Good"
Color: "&2"
Kill Penalty: -10.0
Thresholds:
  Low: 10000
  High: 19999
Karma Gain Repeat Multiplier: 1.0
Karma Loss Repeat Multiplier: 2.0
Karma Limit:
  Amount: 500.0

Actions:
  PASSIVE: chance = 1.0; amount = 5.0; interval = 600; permission = karma.action.passive
  PLAYER_HITTING: chance = 1.0; amount = -2.0; permission = karma.action.hitting.player
  TRADING: chance = 1.0; amount = 3.0; permission = karma.action.trading

Effects:
  EXP_MULTIPLIER: chance = 1.0; mult = 1.1; permission = karma.effect.exp_mult; sound = entity.experience_orb.pickup(1.0, 2.0)
  LOOT_GENERATION: chance = 0.5; mult = 1.25; permission = karma.effect.loot; sound = block.note_block.bell(1.0, 1.0)
```