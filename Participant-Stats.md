# ParticipantStats

Collection extension for [ParticipantStats](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
ParticipantStats extends Collection {

    public firstBloodAssist: boolean

    public visionScore: double

    public magicDamageDealtToChampions: double

    public damageDealtToObjectives: double

    public totalTimeCrowdControlDealt: int

    public longestTimeSpentLiving: int

    public nodeNeutralizeAssist: int

    public totalScoreRank: int

    public neutralMinionsKilled: int

    public damageDealtToTurrets: double

    public physicalDamageDealtToChampions: double

    public nodeCapture: int

    public totalUnitsHealed: int

    public wardsKilled: int

    public largestCriticalStrike: int

    public largestKillingSpree: int

    public teamObjective: int

    public magicDamageDealt: double

    public neutralMinionsKilledTeamJungle: double

    public damageSelfMitigated: double

    public firstInhibitorKill: boolean

    public trueDamageTaken: double

    public nodeNeutralize: int

    public combatPlayerScore: int

    public perkPrimaryStyle: int

    public goldSpent: int

    public trueDamageDealt: double

    public participantId: int

    public totalDamageTaken: double

    public physicalDamageDealt: double

    public sightWardsBoughtInGame: int

    public totalDamageDealtToChampions: double

    public physicalDamageTaken: double

    public magicalDamageTaken: double

    public totalPlayerScore: int

    public win: boolean

    public objectivePlayerScore: int

    public totalDamageDealt: double

    public neutralMinionsKilledEnemyJungle: int

    public wardsPlaced: int

    public perkSubStyle: int

    public turretKills: int

    public firstBloodKill: boolean

    public trueDamageDealtToChampions: double

    public goldEarned: int

    public killingSprees: int

    public altarsCaptured: int

    public firstTowerAssist: boolean

    public firstTowerKill: boolean

    public champLevel: int

    public nodeCaptureAssist: int

    public inhibitorKills: int

    public firstInhibitorAssist: boolean

    public visionWardsBoughtInGame: int

    public altarsNeutralized: int

    public totalHeal: double

    public totalMinionsKilled: int

    public timeCCingOthers: double

    public kills: int

    public doubleKills: int

    public tripleKills: int

    public quadraKills: int

    public pentaKills: int

    public largestMultiKill: int

    public assists: int

    public deaths: int

    public unrealKills: int

    public item0: int

    public item1: int

    public item2: int

    public item3: int

    public item4: int

    public item5: int

    public item6: int

    public perk0: int

    public perk1: int

    public perk2: int

    public perk3: int

    public perk4: int

    public perk5: int

    public statPerk0: int

    public statPerk1: int

    public statPerk2: int

    public perk0Var1: int

    public perk0Var2: int

    public perk0Var3: int

    public perk1Var1: int

    public perk1Var2: int

    public perk1Var3: int

    public perk2Var1: int

    public perk2Var2: int

    public perk2Var3: int

    public perk3Var1: int

    public perk3Var2: int

    public perk3Var3: int

    public perk4Var1: int

    public perk4Var2: int

    public perk4Var3: int

    public perk5Var1: int

    public perk5Var2: int

    public perk5Var3: int

    public playerScore0: int

    public playerScore1: int

    public playerScore2: int

    public playerScore3: int

    public playerScore4: int

    public playerScore5: int

    public playerScore6: int

    public playerScore7: int

    public playerScore8: int

    public playerScore9: int

    public ParticipantStats::getMultiKills( void ): int

    public ParticipantStats::getGoldUsage( void ): float|int

    public ParticipantStats::getDamageToChampions( void ): array

    public ParticipantStats::getDamageAmounts( void ): array

    public ParticipantStats::getKDAString( void ): string

    public ParticipantStats::getKDAArray( void ): array

    public ParticipantStats::getItemList( void ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `firstBloodAssist` | `boolean` |  Did user take part in the first blood |
| `visionScore` | `double` |  Vision score for player that game |
| `magicDamageDealtToChampions` | `double` |  |
| `damageDealtToObjectives` | `double` |  Damage dealt to large monsters |
| `totalTimeCrowdControlDealt` | `int` |  Crowd control dealt |
| `longestTimeSpentLiving` | `int` |  Longest time alive |
| `nodeNeutralizeAssist` | `int` |  |
| `totalScoreRank` | `int` |  |
| `neutralMinionsKilled` | `int` |  Jungle monsters killed |
| `damageDealtToTurrets` | `double` |  |
| `physicalDamageDealtToChampions` | `double` |  |
| `nodeCapture` | `int` |  |
| `totalUnitsHealed` | `int` |  |
| `wardsKilled` | `int` |  Amount of wards of any type killed |
| `largestCriticalStrike` | `int` |  |
| `largestKillingSpree` | `int` |  |
| `teamObjective` | `int` |  |
| `magicDamageDealt` | `double` |  |
| `neutralMinionsKilledTeamJungle` | `double` |  Jungle monsters killed in own jungle |
| `damageSelfMitigated` | `double` |  Self mitigated damage  |
| `firstInhibitorKill` | `boolean` |  |
| `trueDamageTaken` | `double` |  |
| `nodeNeutralize` | `int` |  |
| `combatPlayerScore` | `int` |  |
| `perkPrimaryStyle` | `int` |  Primary rune path |
| `goldSpent` | `int` |  |
| `trueDamageDealt` | `double` |  |
| `participantId` | `int` |  Participant ID |
| `totalDamageTaken` | `double` |  |
| `physicalDamageDealt` | `double` |  |
| `sightWardsBoughtInGame` | `int` |  Control wards bought |
| `totalDamageDealtToChampions` | `double` |  |
| `physicalDamageTaken` | `double` |  |
| `magicalDamageTaken` | `double` |  |
| `totalPlayerScore` | `int` |  |
| `win` | `boolean` |  Did player win |
| `objectivePlayerScore` | `int` |  |
| `totalDamageDealt` | `double` |  |
| `neutralMinionsKilledEnemyJungle` | `int` |  Jungle monsters killed in enemy jungle |
| `wardsPlaced` | `int` |  Amount of wards placed of any type |
| `perkSubStyle` | `int` |  Secondary rune path |
| `turretKills` | `int` |  Last hits on towers |
| `firstBloodKill` | `boolean` |  |
| `trueDamageDealtToChampions` | `double` |  |
| `goldEarned` | `int` |  |
| `killingSprees` | `int` |  |
| `altarsCaptured` | `int` |  Treeline altars captured |
| `firstTowerAssist` | `boolean` |  |
| `firstTowerKill` | `boolean` |  |
| `champLevel` | `int` |  End of game level |
| `nodeCaptureAssist` | `int` |  |
| `inhibitorKills` | `int` |  |
| `firstInhibitorAssist` | `boolean` |  |
| `visionWardsBoughtInGame` | `int` |  |
| `altarsNeutralized` | `int` |  |
| `totalHeal` | `double` |  |
| `totalMinionsKilled` | `int` |  |
| `timeCCingOthers` | `double` |  |
| `kills` | `int` |  |
| `doubleKills` | `int` |  |
| `tripleKills` | `int` |  |
| `quadraKills` | `int` |  |
| `pentaKills` | `int` |  |
| `largestMultiKill` | `int` |  |
| `assists` | `int` |  |
| `deaths` | `int` |  |
| `unrealKills` | `int` |  Hexakills in Hexakill gamemode |
| `item0` | `int` |  Top left item |
| `item1` | `int` |  Top middle item |
| `item2` | `int` |  Top right item |
| `item3` | `int` |  Bottom left item |
| `item4` | `int` |  Bottom middle item |
| `item5` | `int` |  Bottom right item |
| `item6` | `int` |  Sight ward |
| `perk0` | `int` |  Keystone |
| `perk1` | `int` |  Primary path  |
| `perk2` | `int` |  Primary path  |
| `perk3` | `int` |  Primary path  |
| `perk4` | `int` |  Secondary path  |
| `perk5` | `int` |  Secondary path  |
| `statPerk0` | `int` |  Top row stat |
| `statPerk1` | `int` |  Middle row stat |
| `statPerk2` | `int` |  Bottom row stat |
| `perk0Var1` | `int` |  Keystone |
| `perk0Var2` | `int` |  |
| `perk0Var3` | `int` |  |
| `perk1Var1` | `int` |  Primary path  |
| `perk1Var2` | `int` |  |
| `perk1Var3` | `int` |  |
| `perk2Var1` | `int` |  Primary path  |
| `perk2Var2` | `int` |  |
| `perk2Var3` | `int` |  |
| `perk3Var1` | `int` |  Primary path  |
| `perk3Var2` | `int` |  |
| `perk3Var3` | `int` |  |
| `perk4Var1` | `int` |  Secondary path  |
| `perk4Var2` | `int` |  |
| `perk4Var3` | `int` |  |
| `perk5Var1` | `int` |  Secondary path  |
| `perk5Var2` | `int` |  |
| `perk5Var3` | `int` |  |
| `playerScore0` | `int` |  Dominion scores |
| `playerScore1` | `int` |  |
| `playerScore2` | `int` |  |
| `playerScore3` | `int` |  |
| `playerScore4` | `int` |  |
| `playerScore5` | `int` |  |
| `playerScore6` | `int` |  |
| `playerScore7` | `int` |  |
| `playerScore8` | `int` |  |
| `playerScore9` | `int` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getMultiKills`  | ` void ` | `int` | Gets amount of multikills a player had |
| `getGoldUsage`  | ` void ` | `float,int` | Return how much of the earned gold a user spent |
| `getDamageToChampions`  | ` void ` | `array` | Get the total damage ddealt to champions |
| `getDamageAmounts`  | ` void ` | `array` | Get the total damage dealt amounts |
| `getKDAString`  | ` void ` | `string` | Get player KDA as string |
| `getKDAArray`  | ` void ` | `array` | Get player KDA as an array |
| `getItemList`  | ` void ` | `array` | Get the items as an array instead of indexing each property |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

