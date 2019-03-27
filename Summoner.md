# Summoner

Collection extension for [Summoner](//google.com).

# Class Synopsis

```php
Summoner extends Collection {

    Summoner::getIconLink( any $provider = ddragon ): string
    Summoner::rankedPositions( void ): mixed
    Summoner::matchlist( void ): mixed
    Summoner::masteryScore( void ): mixed
    Summoner::masteries( void ): mixed
    Summoner::liveGame( void ): mixed
    Summoner::code( void ): mixed
    Collection::__construct( any $stack ): void

    Collection::setRegion( any $region ): void
    Collection::put( any $key, any $value ): $this
    Collection::all( void ): array
    Collection::merge( any $stack ): Collection
    Collection::json( void ): false|string
    Collection::exists( any $key ): bool
    Collection::each( Closure $closure ): $this
    Collection::filter( Closure $closure ): array
    Collection::keys( void ): array
    Collection::map( Closure $closure ): array
    Collection::count( any $recursive = 0 ): int
    Collection::offsetGet( any $offset ): mixed|null
    Collection::offsetSet( any $offset, any $value ): void
    Collection::offsetUnset( any $offset ): void
    Collection::offsetExists( any $offset ): bool
    Collection::getIterator( void ): ArrayIterator|\Traversable
    Collection::serialize( void ): string
    Collection::unserialize( any $serialized ): mixed|void
    Collection::__get( any $key ): mixed|null
}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|

# Methods

This class does not have any class methods.

