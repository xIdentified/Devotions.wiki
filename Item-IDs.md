Here is how you can format vanilla items and items from other plugins in `rituals.yml`. Custom items aren't supported for offerings yet, but are planned.

**Vanilla Items**
```
    item:
      type: "VANILLA"
      id: "IRON_SWORD"
```

**MMOItems** (Work in progress, not supported yet)<nl>
Use the `MMOITEM` type. The format for MMOItem id is: `<ITEM-TYPE>_<ITEM-ID>`
```
    item:
      type: "MMOITEM"
      id: "DAGGER_BAPHOMETS_DAGGER"
```

**ItemsAdder** (Planned, haven't started)