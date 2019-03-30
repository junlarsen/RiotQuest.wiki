# MatchEvent

Collection extension for [MatchEvent](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatchTimeline).

# Class Synopsis


```php
MatchEvent extends Collection {

    public eventType: string

    public towerType: string

    public teamId: int

    public ascendedType: string

    public killerId: int

    public levelUpType: string

    public pointCaptured: string

    public assistingParticipantIds: IntList

    public wardType: string

    public monsterType: string

    public type: string

    public skillSlot: int

    public victimId: int

    public timestamp: double

    public afterId: int

    public monsterSubType: string

    public laneType: string

    public itemId: int

    public participantId: int

    public buildingType: string

    public creatorId: int

    public position: MatchPosition

    public beforeId: int

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `eventType` | `string` |  Which type of event this was |
| `towerType` | `string` |  If tower related event |
| `teamId` | `int` |  Team which got this event |
| `ascendedType` | `string` |  Ascension type if ascension |
| `killerId` | `int` |  Killer participant ID |
| `levelUpType` | `string` |  Level up type |
| `pointCaptured` | `string` |  Ascension point ID which was captured |
| `assistingParticipantIds` | `IntList` |  All other participants which took part of this event |
| `wardType` | `string` |  Ward type |
| `monsterType` | `string` |  Monster type |
| `type` | `string` |  Event type |
| `skillSlot` | `int` |  Skill slot used |
| `victimId` | `int` |  If the event happened against another player |
| `timestamp` | `double` |  Timestamp of event |
| `afterId` | `int` |  |
| `monsterSubType` | `string` |  Monster sub type |
| `laneType` | `string` |  Lane type |
| `itemId` | `int` |  Item id |
| `participantId` | `int` |  Participant which triggered this event |
| `buildingType` | `string` |  Building type |
| `creatorId` | `int` |  |
| `position` | `MatchPosition` |  Location on map where event occurred |
| `beforeId` | `int` |  |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

