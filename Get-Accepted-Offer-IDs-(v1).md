# GET /u/:user_id/o/accepted/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/u/:user_id/o/accepted/json`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:user_id` | string | The hex ID of the barter.vg user |

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | An array of accepted offer ID's of user `:user_id` |

## Example
```
GET https://bartervg.com/u/48e/o/accepted/json/
```
```json
[4033265]
```