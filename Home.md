# RiotQuest

RiotQuest is a modern PHP 7+ framework for the League of Legends API

The framework aims at giving you a simple way to interact with the API.

Here's a list of some of RiotQuest's features.

- [Automatic Rate Limiting](Rate-Limiting): The rate limiter component prevents you from passing the rate limits - no blacklists or 429's! And of course it's automatic!
- [Automatic Caching](Caching): The framework caches every successful request - automatically!
- [Custom Collections](Return-Types): Every request returns an object which makes data management significantly easier!
- Standarized with PSR-1, PSR-2, PSR-4 & PSR-16

The entire project is licensed under the MIT License.

# Getting Started

## Prerequisites

The library uses Composer for autoloading and dependency management. Here is a list of things you'll need to get started with RiotQuest.

- PHP 7.0+
- ext-json
- ext-curl
- Composer
- Object Oriented Programming knowledge

## Installation

To install RiotQuest, simply install it using Composer.

```bash
$ composer require supergrecko/riot-quest
```

## Usage

To get you started, we've created a 3-step guide to working with the framework. 

This guide should get you up and working.

- [Creating the Client](Creating-the-Client)
- [Sending the Request](Sending-the-Request)
- [Handling the Response](Handling-the-Response)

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