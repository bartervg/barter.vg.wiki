# GET /bundle/:bundle_id/json
## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/bundle/:bundle_id/json`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:bundle_id` | number | The [bundle ID](https://github.com/bartervg/barter.vg/wiki/Get-Bundles-(v1)) |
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
> | `bundles.:bundle_id.meta.approved` | boolean | `TODO` |
> | `bundles.:bundle_id.meta.title` | string | `TODO` |
> | `bundles.:bundle_id.games` | object | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id` | object | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.type` | number | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.id` | number | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.item_id` | number | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.tier` | number | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.included` | object | `TODO` |
> | `bundles.:bundle_id.games.:bundle_id.included.:index` | number | `TODO` |

## Example
```
GET https://barter.vg/bundle/1/json
```
```json
{
    "bundles": {
        "1": {
            "meta": {
                "store": 3,
                "storename": "Humble Bundle",
                "start": 1272992400,
                "end": 1273906800,
                "url": "http://web.archive.org/web/20100517091615/http://www.wolfire.com/humble",
                "approved": true,
                "title": "The Humble Indie Bundle"
            },
            "games": {
                "1": {
                    "type": 2,
                    "id": 4991,
                    "item_id": 35899,
                    "tier": 1,
                    "included": {
                        "1": 22000,
                        "2": 24420,
                        "3": 9500,
                        "4": 22180,
                        "5": 25010,
                        "6": 40720
                    }
                },
                "2": {
                    "type": 2,
                    "id": 85841,
                    "item_id": 130743,
                    "tier": 1,
                    "included": {
                        "1": 40720,
                        "2": 420690
                    }
                }
            }
        }
    }
}
```