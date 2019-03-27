# Sending the Request

Now that your Client is configured and ready to go, we'll have a look at how to fetch data from the API.

RiotQuest provides a simple interface to pull data from the API. Everything is done from the `RiotQuest\Client` class. Here's an example.

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use RiotQuest\Client;

// GET account data from north-america and cache the response for 3600 seconds
$summoner = Client::summoner('na1', 3600)->name('RiotSchmick');

?>
```

This will pull the summoner data from `RiotSchmick`'s account and put it inside a `SummonerCollection`. You can read more about return types [here](#Return-Types).

## Schema

Every single endpoint takes two arguments: `region` and `ttl`.

The region parameter is to define which region you're sending the request to and the ttl parameter is how long the item shall live inside the cache, in seconds.

There's region aliases for every region to simplify regions. You can see every definition [here](https://github.com/supergrecko/RiotQuest/blob/master/src/RiotQuest/Components/Framework/Engine/Library.php#L35).

# API Reference

## Champion Mastery V4

The Champion Mastery V4 endpoints are located under the `Client::mastery` methods.

| Method | Arguments | Response Type | Description |
|--------|-----------|---------------|-------------|
| `Mastery::all()` | `string $id`: Encrypted Summoner ID | [ChampionMasteryList](Champion-Mastery-List) | Get every mastery record for summoner. |
| `Mastery::id()` | `string $id`: Encrypted Summoner ID, `int $champion`: Champion ID | [ChampionMastery](ChampionMastery) | Get a single record by champion id for summoner. |
| `Mastery::score()` | `string $id`: Encrypted Summoner ID | Integer | Get the total champion score points for summoner. |

## Champion V3

The Champion V3 endpoints are located under the `Client::champion` methods.

| Method | Arguments | Response Type | Description |
|--------|-----------|---------------|-------------|
| `Champion::rotation()` | None | [ChampionInfo](Champion-Info) | Get the current Champion rotations. |

## League V4

The League V4 endpoints are located under the `Client::league` methods.

> Game Queue can be either 'RANKED_SOLO_5x5', 'RANKED_FLEX_SR' or 'RANKED_FLEX_TT'.

| Method | Arguments | Response Type | Description |
|--------|-----------|---------------|-------------|
| `League::id()` | `string $id`: League ID | [League](League) | Get a League by its league id. |
| `League::challenger()` | `string $queue`: Game Queue | [League](League) | Get the current challenger ladder. |
| `League::master()` | `string $queue`: Game Queue | [League](League) | Get the current master ladder. |
| `League::grandmaster()` | `string $queue`: Game Queue | [League](League) | Get the current grandmaster ladder. |
| `League::positions()` | `string $id`: Encrypted Summoner ID | [LeaguePositionList](League-Position-List) | Get the current positions for a summoner |
