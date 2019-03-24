# Caching

RiotQuest also automatically caches every successful request from the API.

For RiotQuest to be able to cache items, you'll need a Cache Provider, which is compliant with [PSR-16](https://www.php-fig.org/psr/psr-16/). The package automatically requires `symfony/cache` so you don't need to find your own Cache Provider. You can make RiotQuest use your own CacheProvider, the only requirement to use your own CacheProvider is to have your Cache class implement `Psr\SimpleCache\CacheInterface` which you can find [here](https://github.com/php-fig/simple-cache/blob/master/src/CacheInterface.php).

# How to use Symfony's Cache

If you don't feel like using your own Cache Provider, you can always use Symfony's Cache which is automatically vendored along with RiotQuest.

Have a look at the example from the homepage.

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

As you can see, we just initialize the client with a new FilesystemCache instance. To use your own cache provider, simply replace the `new FilesystemCache()` with an instance of your cache class.
