# GET /browse/bundles/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/browse/bundles/json`

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:sku` | object | Key `:sku` is a steam appid or subid and the value is an object |
> | `:sku.bundles` | number | The amount of bundles this steam app has been in<br /> `TODO: What kind of bundles are counted?` |
> | `:sku.bundles_packages` | number | `TODO` |
> | `:sku.bundles_notcounted` | number | `TODO` |


## Example
```
GET https://barter.vg/browse/bundles/json
```
```json
{
  ...
  "1250": {
    "bundles": 19,
    "bundles_packages": 3,
    "bundles_notcounted": 1
  },
  ...
}
```