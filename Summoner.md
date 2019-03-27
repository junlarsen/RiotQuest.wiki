# Summoner

Collection extension for [Summoner](//google.com).

# Class Synopsis

```php
Summoner extends Collection {

    public Summoner::getIconLink( any $provider = ddragon ): string
    public Summoner::rankedPositions( void ): mixed
    public Summoner::matchlist( void ): mixed
    public Summoner::masteryScore( void ): mixed
    public Summoner::masteries( void ): mixed
    public Summoner::liveGame( void ): mixed
    public Summoner::code( void ): mixed

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|

# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| getIconLink  | asdf | string | Get the current summoner icon link |
| rankedPositions  | asdf | mixed | Get the ranked positions for summoner |
| matchlist  | asdf | mixed | Get the matchlist for summoner |
| masteryScore  | asdf | mixed | Get the total mastery score for summoner |
| masteries  | asdf | mixed | Get all masteries for summoner |
| liveGame  | asdf | mixed | Get the live game for summoner |
| code  | asdf | mixed | Get the set third-party-code for summoner |
| __construct  | asdf | void | Create a new Collection |
| setRegion  | asdf | void | Set request origin region |
| put  | asdf | $this | Adds a key and value pair into collection |
| all  | asdf | array | Gets all the items |
| merge  | asdf | Collection | Merges two stacks |
| json  | asdf | false|string | Json encodes the stack |
| exists  | asdf | bool | Performs array_key_exists on collection |
| each  | asdf | $this | Runs a foreach on collection calling Closure each time |
| filter  | asdf | array | Performs an array_filter on collection |
| keys  | asdf | array | Get array keys for collection |
| map  | asdf | array | Performs an array_map on collection |
| count  | asdf | int | Count of items in array |
| offsetGet  | asdf | mixed|null | ArrayAccess implementation |
| offsetSet  | asdf | void | ArrayAccess implementation |
| offsetUnset  | asdf | void | ArrayAccess implementation |
| offsetExists  | asdf | bool | ArrayAccess implementation |
| getIterator  | asdf | ArrayIterator|\Traversable | ArrayIterator implementation |
| serialize  | asdf | string | Serializes the stack |
| unserialize  | asdf | mixed|void | Unserialize a stack |
| __get  | asdf | mixed|null |  |

