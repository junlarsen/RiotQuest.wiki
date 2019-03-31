# ParticipantTimeline

Collection extension for [ParticipantTimeline](https://developer.riotgames.com/api-methods/#match-v4/GET_getMatch).

# Class Synopsis


```php
ParticipantTimeline extends Collection {

    public lane: string

    public participantId: int

    public csDiffPerMinDeltas: IntList

    public goldPerMinDeltas: IntList

    public xpDiffPerMinDeltas: IntList

    public creepsPerMinDeltas: IntList

    public xpPerMinDeltas: IntList

    public role: string

    public damageTakenDiffPerMinDeltas: IntList

    public damageTakenPerMinDeltas: IntList

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `lane` | `string` |  Which lane player was in |
| `participantId` | `int` |  Participant ID of player |
| `csDiffPerMinDeltas` | `IntList` |  List of cs per minute differences |
| `goldPerMinDeltas` | `IntList` |  List of gold per minute |
| `xpDiffPerMinDeltas` | `IntList` |  List of xp diff per minute differences |
| `creepsPerMinDeltas` | `IntList` |  List of jungle creeps per minute |
| `xpPerMinDeltas` | `IntList` |  List of xp per minute |
| `role` | `string` |  Role player was in |
| `damageTakenDiffPerMinDeltas` | `IntList` |  Damage taken per minute differences |
| `damageTakenPerMinDeltas` | `IntList` |  Damage taken mer minute |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

