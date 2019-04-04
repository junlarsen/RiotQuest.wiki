# LeaguePositionList

Collection extension for [LeaguePositionList](https://developer.riotgames.com/api-methods/#league-v4/GET_getAllLeaguePositionsForSummoner).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
LeaguePositionList extends Collection {

    public LeaguePositionList::getSoloQueue( void ): LeaguePosition

    public LeaguePositionList::getFlexTreeline( void ): LeaguePosition

    public LeaguePositionList::getFlexRift( void ): LeaguePosition

    public LeaguePositionList::getRankedQueues( void ): StringList

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSoloQueue`  | ` void ` | `LeaguePosition` | Get the SoloQ LeaguePosition |
| `getFlexTreeline`  | ` void ` | `LeaguePosition` | Get the 3v3 LeaguePosition |
| `getFlexRift`  | ` void ` | `LeaguePosition` | Get the 5v5 LeaguePosition |
| `getRankedQueues`  | ` void ` | `StringList` | Get the queues this user is ranked in |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

