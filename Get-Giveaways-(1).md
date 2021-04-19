# GET /giveaways/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/giveaways/json`

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | :giveaway_id | object | Key `:giveaway_id` is the incrementing ID of the giveaway that is viewable at https://barter.vg/giveaway/:giveaway_id/ |
> | :giveaway_id.item_id | number | the Barter item ID |
> | :giveaway_id.platform_id | number | the Barter source ID of the platform (e.g. 1 = Steam app) TODO: where to find the list of source IDs?  |
> | :giveaway_id.sku | number | Determines if the trading cards can be listed on the [Steam Market](https://steamcommunity.com/market/) |
> | :giveaway_id.title | string | The title of the item in the giveaway |
> | :giveaway_id.type_id | number | The type of giveaway TODO: where to find the list of giveaway types? | 

## Example
```
GET https://barter.vg/giveaways/json
```
```json
{
  ...
  "1": {
    "item_id": 139254,
    "platform_id": 66,
    "sku": null,
    "title": "Dandara: Trials of Fear Edition",
    "type_id": true
  },
  ...
}
```