# GET /bundles/json
## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/bundles/json`
## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `bundles` | object | `TODO` |
> | `bundles.:bundle_id` | object | `TODO` |
> | `bundles.:bundle_id.meta` | object | `TODO` |
> | `bundles.:bundle_id.meta.store` | number | `TODO` |
> | `bundles.:bundle_id.meta.storename` | string | `TODO` |
> | `bundles.:bundle_id.meta.start` | number | `TODO` |
> | `bundles.:bundle_id.meta.end` | number | `TODO` |
> | `bundles.:bundle_id.meta.url` | string | `TODO` |
> | `bundles.:bundle_id.meta.title` | string | `TODO` |
> | `bundles.:bundle_id.games` | object | `TODO` |
> | `bundles.:bundle_id.games.:index` | object | `TODO` |
> | `bundles.:bundle_id.games.:index.type` | number | `TODO` |
> | `bundles.:bundle_id.games.:index.id` | number | `TODO` |
> | `bundles.:bundle_id.games.:index.item_id` | number | `TODO` |
> | `bundles.:bundle_id.games.:index.tier` | number | `TODO` |

## Example
```
GET https://barter.vg/bundles/json
```
```json
{
    "bundles": {
        "1154": {
            "meta": {
                "store": 33,
                "storename": "HRK",
                "start": 1446519600,
                "end": 1483246740,
                "url": "http://www.hrkgame.com/randomkeyshop/make-bundle/",
                "title": "HRK Make A Bundle"
            },
            "games": {
                "1": {
                    "type": 1,
                    "id": 774921,
                    "item_id": 60658,
                    "tier": 1
                },
                ...
            }
        },
        ...
    }
}
```