# Message

Collection extension for [Message](https://developer.riotgames.com/api-methods/#lol-status-v3/GET_getShardData).

# Class Synopsis


```php
Message extends Collection {

    public severity: string

    public author: string

    public created_at: string

    public translations: TranslationList

    public updated_at: string

    public content: string

    public id: string

    public Message::getTranslation( any $locale ): mixed

    public Message::getCreationDate( void ): Carbon|\Carbon\CarbonInterface

    public Message::getLastUpdateDate( void ): Carbon|\Carbon\CarbonInterface

}
```

# Properties

| Property | Data Type | Description |
|----------|-----------|-------------|
| `severity` | `string` |  How severe this incident was |
| `author` | `string` |  Who created this message |
| `created_at` | `string` |  When was this message created |
| `translations` | `TranslationList` |  Translations of message |
| `updated_at` | `string` |  Last time message was updated |
| `content` | `string` |  Contents of message |
| `id` | `string` |  ID of message |
# Methods

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `getTranslation`  | `any $locale` | `mixed` | Get a translation by locale code |
| `getCreationDate`  | ` void ` | `Carbon,\Carbon\CarbonInterface` | Get the Carbon interface for creation date |
| `getLastUpdateDate`  | ` void ` | `Carbon,\Carbon\CarbonInterface` | Get the Carbon interface for last update time |

> This document was generated using Reflection. If you see any errors, please let us know by opening an issue.

