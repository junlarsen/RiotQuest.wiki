# Participant

Collection extension for [Participant](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getFeaturedGames).

# Class Synopsis


```php
Participant extends Collection {

    public profileIconId: double

    public championId: double

    public summonerName: string

    public bot: boolean

    public spell1Id: double

    public spell2Id: double

    public teamId: double

    public Participant::getSummoner( void ): Summoner

    public Participant::getProfileIcon( void ): string

    public Participant::getChampionIcon( void ): string

    public Participant::getChampionName( void ): string

    public Participant::getTeamName( void ): string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `profileIconId` | `double` |  Summoner icon for participant |
| `championId` | `double` |  Champion participant played |
| `summonerName` | `string` |  Summoner name of participant |
| `bot` | `boolean` |  Is this participant a bot |
| `spell1Id` | `double` |  Left summoner spell ID |
| `spell2Id` | `double` |  Right summoner spell ID |
| `teamId` | `double` |  Team played played on |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getSummoner`  | ` void ` | `Summoner` | Get the summoner object of this participant |
| `getProfileIcon`  | ` void ` | `string` | Get the champion icon for this player |
| `getChampionIcon`  | ` void ` | `string` | Get the champion icon for this participant |
| `getChampionName`  | ` void ` | `string` | Get the champion name for this participant |
| `getTeamName`  | ` void ` | `string` | Get the team name ( BLUE or RED ) |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

