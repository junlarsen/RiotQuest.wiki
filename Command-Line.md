> Notice: The command line is still in active development and is not completely documented.

RiotQuest uses the command line for two things. To manage your cache, and to make requests from the command line.

The binary file can be located in `bin/` in the base directory or in the `vendor/bin` directory via composer.

# Command List

- Make
    - [make:templates](#Make--templates): Generate collection templates 
    - [make:static](#Make--static): Generate static data
- Cache
    - [cache:clear](#Cache--clear): Clear the certain cache components
- Champion
    - [champion:rotation](#): Equivalent of `Champion::rotation()`
- Code
    - [code:id](#): Equivalent of `Code::id()`
- League
    - [league:id](#): Equivalent of `League::id()`
    - [league:challenger](#): Equivalent of `League::challenger()`
    - [league:master](#): Equivalent of `League::master()`
    - [league:grandmaster](#): Equivalent of `League::grandmaster()`
    - [league:positions](#): Equivalent of `League::positions()`
- Mastery
    - [mastery:all](#): Equivalent of `Mastery::all()`
    - [mastery:id](#): Equivalent of `Mastery::id()`
    - [mastery:score](#): Equivalent of `Mastery::score()`
- Match
    - [match:id](#): Equivalent of `Match::id()`
    - [match:list](#): Equivalent of `Match::list()`
    - [match:timeline](#): Equivalent of `Match::timeline()`
- Spectator
    - [spectator:featured](#): Equivalent of `Spectator::featured()`
    - [spectator:active](#): Equivalent of `Spectator::active()`
- Status
    - [status:shard](#): Equivalent of `Status::shard()`
- Summoner
    - [summoner:name](#): Equivalent of `Summoner::name()`
    - [summoner:id](#): Equivalent of `Summoner::id()`
    - [summoner:unique](#): Equivalent of `Summoner::unique()`
    - [summoner:account](#): Equivalent of `Summoner::account()`

> Every API endpoint related endpoint returns JSON.

## Make::templates

For the entire collection system which RiotQuest uses we need to have a JSON template. The template describes the collections' indices as well as their types. These are generated automatically if they're not existent upon requesting. This is a command to manually generate these templates.

You should not ever need to use this command, because the framework will make them if they don't exist by itself.

## Make::static

This command takes one parameter which is the locale you'll want to store. This is a locale code from all the ones Riot support. Here's a full list:

- cs_CZ
- de_DE
- el_GR
- en_AU
- en_GB
- en_PH
- en_PL
- en_SG
- en_US
- es_AR
- es_ES
- es_MX
- fr_FR
- hu_HU
- id_ID
- it_IT
- ja_JP
- ko_KR
- pl_PL
- pt_BR
- ro_RO
- ru_RU
- th_TH
- tr_TR
- vn_VN
- zh_CN
- zh_MY
- zh_TW

The command copies most static data, pulled straight from DataDragon into the `/src/storage/static/{locale}` folder. These files are used by the DataDragon service to manage static game assets.

## Cache::clear

This command takes one parameter which can be either `clean`, `store`, `ratelimit`, `templates`

Here's each parameter's description

| Command | Description |
|---------|-------------|
| clean | Wipes the entire cache. |
| store | Wipes all cached requests. |
| ratelimit | Resets current rate limit counts. |
| templates | Wipes all collection templates. |
