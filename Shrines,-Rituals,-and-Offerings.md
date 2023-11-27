# Shrines
Before players can make offerings or perform rituals, they must create a shrine. Players can use `/shrine` once they're following a deity to create one. You can limit the amount of shrines players create in the config with `shrine-limit`. Both offerings and rituals are started by placing an item on the shrine by right-clicking it.<br>
See the page on [item IDs](https://github.com/xIdentified/Devotions/wiki/Item-IDs) for an explanation of the item formats.

# Rituals
Rituals are ceremonies players can perform to interact with their chosen god, leading to rewards or enhancements in game. In `deities.yml`, the rituals players can perform for a given deity are listed under each one. The format for defining rituals is straightforward: under 'rituals', list the key of each ritual as it's listed in `rituals.yml`. You can add only one ritual if you want, or as many as you'd like.<br> For example:

```
rituals:
  - "purification_ritual"
  - "harvest_festival"
```

# Offerings
Offerings are items that players can sacrifice to their deity in exchange for favor. In the `deities.yml` config, offerings are defined under each deity, allowing for a variety of items to be used as offerings, each with their own favor value. The format for defining offerings is an item-favor pair, where the item is a valid Minecraft item ID and the favor is the number representing how much favor the player gains from the item. For instance:

```
offerings:
  - "GOLD_INGOT:5"
  - "NETHER_STAR:50"
```

In this example, offering a Gold Ingot to Baphomet grants 5 favor, while a Nether Star is much more valuable, granting 50 favor. Try to make sure your favor amounts are fair.