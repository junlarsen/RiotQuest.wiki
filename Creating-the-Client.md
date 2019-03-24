# Creating the Client

Before you can send requests to the API you need to set up the RiotQuest Client. This class resides in the `RiotQuest\Client` class and is also the entry point for every single request you'll make to the API. The awesome part about this class is that everything you'll do with it is done using static methods.

This means that you'll be able to initialize the client in once, and it'll be set for the entire project. If you need to change API keys or Cache Provider you can just reinitialize the client using the `Client::initialize` method.

Now that we understand what the initializer does, let's look at the function definition.

```php
public staticClient::initialize (CacheInterface $cache, Token ...$keys): void
```

As we can see, we need to pass a CacheInterface and an arbitrary amount of Tokens to the initializer.

The CacheInterface we're talking about is an instance of `Psr\SimpleCache\CacheInterface` and the Token is a `RiotQuest\Components\Riot\Client\Token`. You can read more about the CacheInterface [here](https://github.com/php-fig/simple-cache), but for now, let's have a look at the Token class.

## Tokens

A token describes an API key from the Riot Games API. Let's look at the constructor for the Token class.

```php
public Token::__construct(string $key, string $type, string $limits): void
```

Here's a table to simplify the explanation of each parameter.

| Parameter | Type | Default | Explanation |
--------------------------------------------
| $key | string | null | The API key, you can get one from [Riot](//developer.riotgames.com). They look something like `RGAPI-1234abcd-5678-efgh`.
| $type | string | null | The type of this API key. Can either be `STANDARD` for a regular API key, or `TOURNAMENT` for a tournament API key.
| $limits | string | null | The limits for this API key, in a `requests:interval` format. If you have 20 requests every 60 seconds you'll insert `20:60`.

Instead of using the entire namespace and the `new` keyword, you can also create a new Token statically using `RiotQuest\Client::token()`. This function takes the exact same parameters as the Token constructor. (It's just an alias to simplify things.)

# Next Steps

Now that you know how to initialize a Client, you'll want to take a look at how you'll send a request using the Client you've just initialized!

[Let's go! Moving onto "Sending the Request"](Sending-the-Request)