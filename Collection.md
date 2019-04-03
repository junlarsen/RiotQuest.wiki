# Collection

Collection extension for [Collection](https://github.com/supergrecko/RiotQuest/wiki/Return-Types).

# Class Synopsis


```php
Collection extends Collection {

    public Collection::__construct( any $stack, any $region =  ): void

    public Collection::setRegion( any $region ): void

    public Collection::put( any $key, any $value ): $this

    public Collection::all( void ): array

    public Collection::merge( any $stack ): Collection

    public Collection::dd( void ): void

    public Collection::json( void ): false|string

    public Collection::exists( any $key ): bool

    public Collection::each( Closure $closure ): $this

    public Collection::filter( Closure $closure ): array

    public Collection::keys( void ): array

    public Collection::map( Closure $closure ): array

    public Collection::count( any $recursive = 0 ): int

    public Collection::jsonSerialize( void ): array|mixed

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
| `__construct`  | `any $stack, any $region = ` | `void` | Create a new Collection |
| `setRegion`  | `any $region` | `void` | Set request origin region |
| `put`  | `any $key, any $value` | `$this` | Adds a key and value pair into collection |
| `all`  | ` void ` | `array` | Gets all the items |
| `merge`  | `any $stack` | `Collection` | Merges two stacks |
| `dd`  | ` void ` | `void` | Dumps the stack and dies |
| `json`  | ` void ` | `false,string` | Json encodes the stack |
| `exists`  | `any $key` | `bool` | Performs array_key_exists on collection |
| `each`  | `Closure $closure` | `$this` | Runs a foreach on collection calling Closure each time |
| `filter`  | `Closure $closure` | `array` | Performs an array_filter on collection |
| `keys`  | ` void ` | `array` | Get array keys for collection |
| `map`  | `Closure $closure` | `array` | Performs an array_map on collection |
| `count`  | `any $recursive = 0` | `int` | Count of items in array |
| `jsonSerialize`  | ` void ` | `array,mixed` |  |
| `offsetGet`  | `any $offset` | `mixed,null` | ArrayAccess implementation |
| `offsetSet`  | `any $offset, any $value` | `void` | ArrayAccess implementation |
| `offsetUnset`  | `any $offset` | `void` | ArrayAccess implementation |
| `offsetExists`  | `any $offset` | `bool` | ArrayAccess implementation |
| `getIterator`  | ` void ` | `ArrayIterator,\Traversable` | ArrayIterator implementation |
| `serialize`  | ` void ` | `string` | Serializes the stack |
| `unserialize`  | `any $serialized` | `mixed,void` | Unserialize a stack |
| `__get`  | `any $key` | `mixed,null` |  |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

