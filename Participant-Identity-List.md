# ParticipantIdentityList

Collection extension for [ParticipantIdentityList](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
ParticipantIdentityList extends Collection {

    public ParticipantIdentityList::getSummoners( void ): Collection

    public ParticipantIdentityList::getSummonerNames( void ): Collection

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummoners`  | ` void ` | `Collection` | Get all the summoner objects in this game |
| `getSummonerNames`  | ` void ` | `Collection` | Get each summoner name |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

