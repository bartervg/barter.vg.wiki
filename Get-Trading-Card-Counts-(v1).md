# GET /browse/cards/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/browse/cards/json`

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:sku` | object | Key `:sku` is a steam appid or subid and the value is an object |
> | `:sku.cards` | number | The amount of [trading cards](https://steamcommunity.com/tradingcards) this steam app has |
> | `:sku.bundles` | number | The amount of bundles this steam app has been in<br /> `TODO: What kind of bundles are counted?` |
> | `:sku.marketable` | boolean | Determines if the trading cards can be listed on the [Steam Market](https://steamcommunity.com/market/) |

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