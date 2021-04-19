# GET /browse/cards/json

## Request

> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `GET /browse/cards/json`


## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | :steam_appid | object | Key `:steam_appid` is a steam appid and the value is an object |
> | :steam_appid.cards | number | The amount of [trading cards](https://steamcommunity.com/tradingcards) this steam app has |
> | :steam_appid.bundles | number | The amount of bundles this steam app has been in<br /> `TODO: What kind of bundles are counted?` |
> | :steam_appid.marketable | boolean | Determines if the trading cards can be listed on the [Steam Market](https://steamcommunity.com/market/) |


## Example
```
GET https://barter.vg/browse/cards/json
```
```json
{
  ...
  "440": {
    "cards": 9,
    "bundles": 0,
    "marketable": true
  },
  ...
}
```