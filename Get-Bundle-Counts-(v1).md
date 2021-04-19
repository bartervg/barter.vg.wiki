# GET /browse/bundles/json

## Request

**Host**: `barter.vg` or `bartervg.com`

**Path**: `GET /browse/bundles/json`

## Response
| **Name** | **Type** | **Description** |
|:---|:---|:---|
| :steam_appid | object | Key `:steam_appid` is a steam appid and the value is an object |
| :steam_appid.bundles | number | The amount of bundles this steam app has been in<br /> `TODO: What kind of bundles are counted?` |
| :steam_appid.bundles_packages | number | `TODO` |
| :steam_appid.bundles_notcounted | number | `TODO` |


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