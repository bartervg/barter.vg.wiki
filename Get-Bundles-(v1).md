# GET /bundles/json
## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/bundles/json`
## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `bundles` | object | `TODO` |
> | `bundles.1154` | object | `TODO` |
> | `bundles.1154.meta` | object | `TODO` |
> | `bundles.1154.meta.store` | number | `TODO` |
> | `bundles.1154.meta.storename` | string | `TODO` |
> | `bundles.1154.meta.start` | number | `TODO` |
> | `bundles.1154.meta.end` | number | `TODO` |
> | `bundles.1154.meta.url` | string | `TODO` |
> | `bundles.1154.meta.title` | string | `TODO` |
> | `bundles.1154.games` | object | `TODO` |
> | `bundles.1154.games.:index` | object | `TODO` |
> | `bundles.1154.games.:index.type` | number | `TODO` |
> | `bundles.1154.games.:index.id` | number | `TODO` |
> | `bundles.1154.games.:index.item_id` | number | `TODO` |
> | `bundles.1154.games.:index.tier` | number | `TODO` |

## Example
```
GET https://barter.vg/bundles/json
```
```json
{
    "bundles": {
        "1154": {            "meta": {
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