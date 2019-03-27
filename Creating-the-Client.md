# Creating the Client

Before you can request data from the API you'll need to insert your API keys into the app. This can be done in two ways. Manually or using [environment loading](Environment).

The cool thing about the Client is that you only need to initialize it once. This is done at load using the environment loader, or whenever you decide to with the manual loader.

All the methods in the `RiotQuest\Client` class are static and the app itself is a singleton.

# Environment Loading

Environment loading can be a little tricky, but when you've got it set up it's extremely powerful.

If you're new to Environments in PHP, we advise you to look into [this description of them.](https://www.php.net/manual/en/reserved.variables.environment.php)

RiotQuest uses six different Environment keys to keep track of everything the Client needs to boot. Here's an example Environment setup which can also be found in the `.env.example` file.

```dotenv
# Whether to use the Environment Loader
RIOTQUEST_LOAD_ENV=false

# PSR-16 Cache Provider
RIOTQUEST_CACHE=\Symfony\Component\Cache\Simple\FilesystemCache

# Tournament Key and its rate limits
# Note that you do not need to have a tournament key to use the library.
RIOTQUEST_TOURNAMENT_KEY=
RIOTQUEST_TOURNAMENT_LIMIT=20:60

# Standard Key and its rate limits
RIOTQUEST_STANDARD_KEY=
RIOTQUEST_STANDARD_LIMIT=20:60
```

The simplest way to load these variables from file into the file is to place it in RiotQuest's directory root. (Same location as the `.env.example` file.). RiotQuest automatically picks up files from this directory.

The other option is to load the variables from file yourself. RiotQuest uses [Symfony's DotEnv](https://symfony.com/doc/current/components/dotenv.html) loader to load its environment. To load a `.env` file outside of the RiotQuest directory is a simple process. Here's an example.

```php
use Symfony\Component\Dotenv\Dotenv;

(new Dotenv())->load('/path/to/file/.env');
```

## To enable Environment loading you need to set the `RIOTQUEST_LOAD_ENV` variable to `true`.

# Manual Loading

To load the Client manually, you'll use the `RiotQuest\Client::initialize` method. Let's have a look at the function synopsis.

```php
public static Client::initialize (CacheInterface $cache, Token ...$keys): void
```

As we can see, we need to pass a CacheInterface and an arbitrary amount of Tokens to the initializer.

> Note: You can add as many keys as you'd like in the method, but only the latest one will be used.
> This is to make Tournament Key usage optional and the ability to overwrite keys at runtime.

The CacheInterface we're talking about is an instance of `Psr\SimpleCache\CacheInterface` and the Token is a `RiotQuest\Components\Riot\Client\Token`. You can read more about the CacheInterface [here](https://github.com/php-fig/simple-cache), but for now, let's have a look at the Token class.

## Tokens

A token describes an API key from the Riot Games API. Let's look at the constructor for the Token class.

```php
public Token::__construct(string $key, string $type, string $limits): void
```

Here's a table to simplify the explanation of each parameter.

| Parameter | Type | Default | Explanation |
|-----------|------|---------|-------------|
| $key | string | null | The API key, you can get one from [Riot Games](//developer.riotgames.com). They look something like `RGAPI-1234abcd-5678-efgh`.
| $type | string | null | The type of this API key. Can either be `STANDARD` for a regular API key, or `TOURNAMENT` for a tournament API key.
| $limits | string | null | The limits for this API key, in a `requests:interval` format. If you have 20 requests every 60 seconds you'll insert `20:60`.

Instead of using the entire namespace and creating a new instance of `Token` you can create a new Token statically using `RiotQuest\Client::token()`. This function takes the exact same parameters as the Token constructor. (It's just an alias to simplify things.)

# Next Steps

Now that you know how to initialize a Client, you'll want to take a look at how you'll send a request using the Client you've just initialized!

[Let's go! Moving onto "Sending the Request"](Sending-the-Request)
