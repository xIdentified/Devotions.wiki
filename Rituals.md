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
init

# Ritual Conditions
init