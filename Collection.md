# Collection

Collection extension for [Collection](//google.com).

# Class Synopsis

```php
Collection extends Collection {

    public Collection::__construct( any $stack ): void

    public Collection::setRegion( any $region ): void
    public Collection::put( any $key, any $value ): $this
    public Collection::all( void ): array
    public Collection::merge( any $stack ): Collection
    public Collection::json( void ): false|string
    public Collection::exists( any $key ): bool
    public Collection::each( Closure $closure ): $this
    public Collection::filter( Closure $closure ): array
    public Collection::keys( void ): array
    public Collection::map( Closure $closure ): array
    public Collection::count( any $recursive = 0 ): int
    public Collection::offsetGet( any $offset ): mixed|null
    public Collection::offsetSet( any $offset, any $value ): void
    public Collection::offsetUnset( any $offset ): void
    public Collection::offsetExists( any $offset ): bool
    public Collection::getIterator( void ): ArrayIterator|\Traversable
    public Collection::serialize( void ): string
    public Collection::unserialize( any $serialized ): mixed|void
    public Collection::__get( any $key ): mixed|null

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|

# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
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

