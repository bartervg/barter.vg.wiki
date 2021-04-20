# GET /u/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/u/json`

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:redirect` | number | 0 = the profile has not been merged with another profile, >0 the profile is merged this profile ID  (91 redirected profiles, from an earlier time when profiles were added by Steam URL and not SteamID64)  |
> | `:steam_persona` | number | The Steam name of the user; if the profile is not claimed, the value will be `"unclaimed profile {barter_hexid}" ` |
> | `:steam_id` | number | The ID64 of the Steam user |
> | `:steam_id_string` | number |  The ID64 of the Steam user as a string |
> | `:active` | number | Barter account status: 1 = Active, -1 = Unavailable  |
> | `:recent_completed` | string | The timestamp of the last completed offer |
> | `:recent_sent` | number | The timestamp of the last sent offer | 
> | `:recent_received` | number | The timestamp of the last received offer | 

## Example
```
GET https://barter.vg/u/json
```
```json
{
  ...
  "a0":{
      "redirect":0,
      "steam_persona":"Barter.vg",
      "steam_id":76561198164997231,
      "steam_id_string":"76561198164997231",
      "active":1,
      "recent_completed":1618686227,
      "recent_sent":1618686964,
      "recent_received":1618768201
   },
   "ba":{
      "redirect":0,
      "steam_persona":"unclaimed profile BA",
      "steam_id":76561198125406556,
      "steam_id_string":"76561198125406556",
      "active":-1,
      "recent_completed":0,
      "recent_sent":0,
      "recent_received":0
   }
  ...
}
```