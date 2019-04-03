Here's a collection of handy examples on how to work with the framework.

# Get a summoners info

```php
<?php
use RiotQuest\Client;

$summoner = Client::summoner('euw')->name('mm yes ok not ok');

?>
```

# Get a players match history

```php
<?php
use RiotQuest\Client;

$matches = Client::summoner('euw')->name('mm yes ok not ok')->getMatchlist();

?>
```

# Get a players third party code

```php
<?php
use RiotQuest\Client;

$code = Client::summoner('euw')->name('mm yes ok not ok')->getExternalCode();

```
