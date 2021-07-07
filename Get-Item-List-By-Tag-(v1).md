# GET /browse/tag/:tag_id/json
## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/browse/tag/:tag_id/json`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:tag_id` | number | The [tag ID](https://github.com/bartervg/barter.vg/wiki/ID-List#tag) |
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