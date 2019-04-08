# CurrentGameParticipantList

Collection extension for [CurrentGameParticipantList](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getCurrentGameInfoBySummoner).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
CurrentGameParticipantList extends Collection {

    public CurrentGameParticipantList::getSummoners( void ): Collection

    public CurrentGameParticipantList::getWhereName( any $name ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummoners`  | ` void ` | `Collection` | Get all the summoner objects in this list |
| `getWhereName`  | `any $name` | `string` | Search for summoner name |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

