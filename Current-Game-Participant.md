# CurrentGameParticipant

Collection extension for [CurrentGameParticipant](https://developer.riotgames.com/api-methods/#spectator-v4/GET_getCurrentGameInfoBySummoner).

# Class Synopsis


```php
CurrentGameParticipant extends Collection {

    public profileIconId: double

    public championId: double

    public summonerName: string

    public gameCustomizationObjects: GameCustomizationObjectList

    public bot: boolean

    public perks: Perks

    public spell1Id: double

    public spell2Id: double

    public teamId: double

    public summonerId: string

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `profileIconId` | `double` |  Summoner Icon ID |
| `championId` | `double` |  Champion ID which player is playing |
| `summonerName` | `string` |  Summoner name of player |
| `gameCustomizationObjects` | `GameCustomizationObjectList` |  Game customization objects |
| `bot` | `boolean` |  Is player a bot |
| `perks` | `Perks` |  Current runes summoner is using |
| `spell1Id` | `double` |  Spell slot one ID |
| `spell2Id` | `double` |  Spell slot two ID |
| `teamId` | `double` |  Team ID for player |
| `summonerId` | `string` |  Summoner ID of player |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

