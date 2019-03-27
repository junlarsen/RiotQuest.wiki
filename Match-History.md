# MatchHistory

Collection extension for [MatchHistory](//google.com).

# Class Synopsis

```php
MatchHistory extends Collection {

    public MatchHistory::findMatch( any $id ): bool
    public MatchHistory::whereQueue( any $id ): array
    public MatchHistory::whereChampion( any $id ): array
    public MatchHistory::whereSeason( any $id ): array

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|

# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| findMatch  | asdf | bool | Checks if given match is in this list |
| whereQueue  | asdf | array | Pulls all matches where Queue is given id |
| whereChampion  | asdf | array | Pulls all matches where Champion is given id |
| whereSeason  | asdf | array | Pulls all matches where Season is given id |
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

