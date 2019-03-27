# LeaguePositionList

Collection extension for [LeaguePositionList](//google.com).

# Class Synopsis

```php
LeaguePositionList extends Collection {

    public LeaguePositionList::solo( void ): LeaguePosition
    public LeaguePositionList::treeline( void ): LeaguePosition
    public LeaguePositionList::flex( void ): LeaguePosition

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|

# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| solo  | asdf | LeaguePosition | Get the SoloQ LeaguePosition |
| treeline  | asdf | LeaguePosition | Get the 3v3 LeaguePosition |
| flex  | asdf | LeaguePosition | Get the 5v5 LeaguePosition |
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

