# RiotQuest

RiotQuest is a modern PHP 7+ framework for the League of Legends API

The framework aims at giving you a simple way to interact with the API.

# Getting Started

## Prerequisites

The library uses Composer for autoloading and dependency management. Here is a list of things you'll need to get started with RiotQuest.

- PHP 7.0+
- ext-json
- ext-curl
- Composer

## Installation

To install RiotQuest, simply install it using Composer.

```bash
$ composer require supergrecko/riot-quest
```

# Examples

Making a request to `https://na1.api.riotgames.com/lol/summoner/v4/summoners/by-name/RiotSchmick?`

```php
use RiotQuest\Client;
use Symfony\Component\Cache\Simple\FilesystemCache;

// initialize the framework
Client::initialize(
    new FilesystemCache(), // any PSR-16 compliant Cache Provider, we use Symfony's as an example
    Client::token(
        'RGAPI-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',
        'STANDARD', // standard api key or TOURNAMENT for tournament key
        '20:60' // 20 requests per 60 seconds
    )
);

// get data!
$summoner = Client::summoner('na')->name('RiotSchmick');
```

# Endpoints

RiotQuest currently supports every endpoint except Tournament related ones.