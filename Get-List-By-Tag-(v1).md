# GET /browse/tag/:tag_id/json
## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/browse/tag/:tag_id/json`
## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:TODO.item_id` | number | `TODO` |

## Example
```
GET https://barter.vg/browse/tag/100/json
```
```json
{
    "2500": {
        "item_id": 1583
    },
    ...
}
```