# StringList

Collection extension for [StringList](https://www.php.net/manual/en/language.types.string.php).

# Class Synopsis

This is a List Collection. RiotQuest uses list objects over native arrays that way we can append functions to them.

Lists work just like regular arrays, but in addition you can append methods to them.

```php
StringList extends Collection {

    public StringList::toLowerCase( void ): StringList

    public StringList::toUpperCase( void ): StringList

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `toLowerCase`  | ` void ` | `StringList` | Runs strtolower on each element |
| `toUpperCase`  | ` void ` | `StringList` | Runs strtoupper on each element |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

