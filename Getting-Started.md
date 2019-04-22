Getting started with RiotQuest is extremely simple. Have a look at this example.

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use RiotQuest\Client;

Client::boot();

$summoner = Client::summoner('euw', 3600)->name('supergrecko');
?>
```

The above example will get the summoner info for the summoner name `supergrecko` on the EUW server, and cache the result for 3600 seconds.

You can now access the data like this:

```php
echo $summoner['summonerName']; // outputs: supergrecko
echo $summoner['profileIconId']; // outputs: 29

// you can also access data like this:
echo $summoner->summonerName;
echo $summoner->profileIconId;
```

The objects also have special methods for almost everything. Make sure to check out the [return types](Return-Types) as well.

# Next steps

Now that you know how to use RiotQuest in the simplest way possible, let's have a deeper look at the different components of the library.

[Go to "Creating the Client"](Creating-the-Client) or [Look at some more examples](Examples)
