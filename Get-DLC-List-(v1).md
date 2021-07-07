# GET /browse/dlc/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/browse/dlc/json`

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:sku` | object | Key `:sku` is the steam appid of the DLC, and the value is an object |
> | `:sku.base_appID` | number | The steam appid of the base game |
> | `:sku.base_item_id` | number | The barter.vg item ID of the base game |

## Example
```
GET https://barter.vg/browse/dlc/json
```
```json
{
    ...
    "456": {
        "base_appID": 440,
        "base_item_id": 2025
    },
    ...
}
```