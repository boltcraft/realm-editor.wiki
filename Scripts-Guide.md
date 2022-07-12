```diff
- WARNING: WIKI UNDER HEAVY CONSTRUCTION - UPDATES DONE WEEKLY
```

# List of all available scripts in game (console mode)

Press ENTER to open the console.

Command:
`/changeUnit [unit-name] [unit-type]`

Description:
Change the unit reloading their abilities and model but remaining the stats.

The unit.name also remains the same of the older unit. So, if you change a skeleton-archer to be a black-knight, the unit.name will continue to be a "skeleton-archer".

The new loaded unit is on this path Characters/[unit-type].json

---

Command:
`/reloadUnit [unit-name]`

Description:
Re-creates the unit by destroying it and spawning it again in the process.

---

Command:
`/resetUnit [unit-name]`

Description:
Sets the unit HP and Energy at full and resets all abilities cooldown.

---

Command:
`/getPosition [unit-name]`

Description:
Returns in the console the current X,Y position of the unit (DEV-MODE-ONLY).

---

Command:
`/setExp [unit] [value]`

Description:
Sets the current experience of unit equal to [value].

---

Command:
`/setGold [player-id] [value]`

Keywords:
[player-id](https://github.com/boltcraft/realm-editor/wiki/triggers#player-id)

Description:
Sets the current gold equal to [value] where player.id equal to [player-id].

---

### [Return to Wiki](https://github.com/boltcraft/realm-editor/wiki)