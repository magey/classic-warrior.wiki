### All events
| Index | Field           | Description                                               |
|:-----:|-----------------|-----------------------------------------------------------|
|   0   | eventName       | SWING_DAMAGE, SPELL_DAMAGE, etc.                          |
|   1   | sourceGUID      | Source unique ID                                          |
|   2   | sourceName      | Source name                                               |
|   3   | sourceFlags     | Source unit flags, see https://wow.gamepedia.com/UnitFlag |
|   4   | sourceRaidFlags | Source raid flags, see https://wow.gamepedia.com/RaidFlag |
|   5   | destGUID        | Target unique ID                                          |
|   6   | destName        | Target name                                               |
|   7   | destFlags       | Target unit flags                                         |
|   8   | destRaidFlags   | Target raid flags                                         |

***

### SWING_DAMAGE / SWING_DAMAGE_LANDED
*SWING_DAMAGE* follows the melee swing timer and is always sent. When Advanced Combat Logging is turned on, *SWING_DAMAGE_LANDED* is also sent which occurs when the actual damage of the melee attack is applied to the target (optionally following batch windows) and includes extra information about the target unit, while extra information about the source unit is added to *SWING_DAMAGE*.

| Index | Field                    | Description                                                 |
|:-----:|--------------------------|-------------------------------------------------------------|
| 9     | infoGUID<sup>*</sup>     | Unique ID of the unit the extra information is provided for |
| 10    | ownerGUID<sup>*</sup>    | Unique ID of owner (in case of pet, etc.)                   |
| 11    | currentHP <sup>*</sup>   | Unit current HP                                             |
| 12    | maxHP<sup>*</sup>        | Unit max HP                                                 |
| 13    | attackPower<sup>*</sup>  | Unit attack power, values seem off for classic              |
| 14    | spellPower<sup>*</sup>   | Unit spell power, values seem off for classic               |
| 15    | armor<sup>*</sup>        | Unit armor                                                  |
| 16    | powerType<sup>*</sup>    | Unit power type, see https://wow.gamepedia.com/Enum_Unit.PowerType|
| 17    | currentPower<sup>*</sup> | Unit current power                                          |
| 18    | maxPower<sup>*</sup>     | Unit max power                                              |
| 19    | powerCost<sup>*</sup>    | Not relevant for normal melee swings                        |
| 20    | positionX<sup>*</sup>    | Unit X position                                             |
| 21    | positionY<sup>*</sup>    | Unit Y position                                             |
| 22    | uiMmapID                 | Map ID, see https://wow.gamepedia.com/UiMapID               |
| 23    | facing<sup>*</sup>       | Unit facing direction in the [0, 2π] range                  |
| 24    | level<sup>*</sup>        | Seems to only make sense when the extra info unit is an NPC |
| 25    | amount                   | Mitigated damage amount                                     |
| 26    | rawAmount                | Raw damage amount (pre-armor, etc.)                         |
| 27    | overkill                 | Overkill amount                                             |
| 28    | school                   | Spell school                                                |
| 29    | resisted                 | Resisted amount                                             |
| 30    | blocked                  | Blocked amount                                              |
| 31    | absorbed                 | Absorbed amount                                             |
| 32    | critical                 | 1 if critical hit, nil otherwise                            |
| 33    | glancing                 | 1 if glancing blow, nil otherwise                           |
| 34    | crushing                 | 1 if crushing blow, nil otherwise                           |

**<sup>\* Only valid when Advanced Combat Logging is turned on, otherwise filled with zeros</sup>**
