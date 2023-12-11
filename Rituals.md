# Rituals
Rituals are ceremonies players can perform to interact with their chosen god, leading to rewards or enhancements in game. In `deities.yml`, the rituals players can perform for a given deity are listed under each one. The format for defining rituals is straightforward: under 'rituals', list the key of each ritual as it's listed in `rituals.yml`. You can add only one ritual if you want, or as many as you'd like.<br> For example:

```
rituals:
  - "purification_ritual"
  - "harvest_festival"
```

The rituals listed in your deity configuration should also be set up in your `rituals.yml` config. Here's an example:
```
  purification_ritual:
    display_name: "Ritual of Purification"
    description: "Purify the lands by vanquishing dark entities"
    favor: 40
    item:
      type: "VANILLA"
      id: "IRON_SWORD"
    conditions:
      time: "NIGHT"
    objectives:
      - type: "PURIFICATION"
        description: "Defeat 6 zombies around the shrine"
        target: "ZOMBIE"
        count: 6
    outcome-command:
      - "effect give @p minecraft:regeneration 30 1"
      - "effect give @p minecraft:strength 60 1"
```

Currently, the 3 objective types are PURIFICATION, MEDITATION, and GATHERING. Purification is killing mobs near the shrine, meditation is sitting in the same spot for the specified time, and gathering is collecting items and returning them to the shrine. Below is how all objectives are formatted:
```
    objectives:
      - type: "PURIFICATION"
        description: "Defeat 6 zombies around the shrine"
        target: "ZOMBIE"
        count: 6
      - type: "MEDITATION"
        description: "Meditate at the shrine for 10 seconds"
        target: PLAYER
        count: 10
      - type: "GATHERING"
        description: "Bring 20 wheat to the shrine"
        target: "WHEAT"
        count: 20
```

# Ritual Objectives
These are the current ritual objectives, more may be added over time. </br>

**Gathering**: This objective requires players to collect specific items and bring them to a shrine. The target field specifies the item type, and count indicates the number of items required.

**Purification**: In the purification objective, players need to defeat a certain number of specified mobs. The target field identifies the entity type, and count represents the number of entities to defeat.

**Meditation**: Have players meditate at a shrine for the specified duration. The count field indicates the time (in seconds) the player needs to meditate.

# Ritual Conditions
Feel free to suggest more conditions in our Discord!
Condition | Description | Possible Inputs
-- | -- | --
Time | Specifies the time of day for the ritual. | "DAY", "NIGHT"
Biome | Indicates the biome in which to perform the ritual. | Names of biomes (e.g., "FOREST", "DESERT")
Weather | Requires specific weather conditions. | "CLEAR", "RAIN", "THUNDER"
Moon Phase | Specifies the required phase of the moon. | "FULL_MOON", "WANING_GIBBOUS", "LAST_QUARTER", "WANING_CRESCENT", "NEW_MOON", "WAXING_CRESCENT", "FIRST_QUARTER", "WAXING_GIBBOUS"
Min Altitude | The minimum altitude for the ritual location. | Numeric value (e.g., 64)
Min Experience | The minimum experience level of the player. | Numeric value (e.g., 15)
Min Health | The minimum health the player must have. | Numeric value (0.0 to 20.0)
Min Hunger | The minimum hunger level the player must maintain. | Numeric value (0 to 20)