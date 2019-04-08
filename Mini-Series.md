# MiniSeries

Collection extension for [MiniSeries](https://developer.riotgames.com/api-methods/#league-v4/GET_getAllLeaguePositionsForSummoner).

# Class Synopsis


```php
MiniSeries extends Collection {

    public progress: string

    public losses: int

    public target: int

    public wins: int

    public MiniSeries::getParsedSeries( void ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `progress` | `string` |  Progression in series |
| `losses` | `int` |  Losses in miniseries |
| `target` | `int` |  |
| `wins` | `int` |  Wins in miniseries |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getParsedSeries`  | ` void ` | `array` | Turn the WLN format into true, false and nulls |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

