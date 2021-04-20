# GET /u/:user_id/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/u/:user_id/json`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:user_id` | string | The hex ID of the barter.vg user |

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:hexid` | string | The Barter hexid of the user |
> | `:steam_id` | number | The ID64 of the Steam user |
> | `:steam_id_string` | number |  The ID64 of the Steam user as a string |
> | `:steam_img` | string | The identifier of the avatar image (the full URL is `https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/:steam_img`) |
> | `:preferences` | object| Values for some of the most important user preferences |
> | `:enhancedbarter` | object | User's settings for Enhanced Barter |
> | `:offers_recent_count` | number | `TODO` | 
> | `:sasara` | number | `TODO` | 
> | `:max_items_per_offer` | number | A value indicating the maximum items that the user accepts in an offer | 

## Example
```
GET https://barter.vg/u/a0/json
```
```json
{
   "hexid":"a0",
   "steam_id":76561198164997231,
   "steam_id_string":"76561198164997231",
   "steam_img":"41\/41d0a0ca20c6b460c10e03c6ff8ef23bc6bb7f9d",
   "preferences":{
      "available":1,
      "contact_pref":3,
      "country_id":0,
      "want_unowned":1,
      "want_tradable":0,
      "want_library":0,
      "want_cards":0,
      "want_givenaway":0,
      "avoid_givenaway":0,
      "want_bundles":0,
      "avoid_bundles":0,
      "want_rating":0,
      "offer_limit":100,
      "auto_update_lists":1
   },
   "enhancedbarter":{
      "setting":1,
      "updated":1557779065
   },
   "offers_recent_count":0,
   "sasara":0,
   "max_items_per_offer":100
}
```