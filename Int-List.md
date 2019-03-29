# IntList

Collection extension for [IntList](https://www.php.net/manual/en/language.types.integer.php).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
IntList extends Collection {

    public IntList::getAverage( void ): float|int

    public IntList::getSum( void ): float|int

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getAverage`  | ` void ` | `float,int` | Returns average of list |
| `getSum`  | ` void ` | `float,int` | Returns sum of all items |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

