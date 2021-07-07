# GET /i/:item_id/json

## Request
> **Host**: `barter.vg` or `bartervg.com`
> 
> **Path**: `/i/:item_id/json`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:item_id` | number | The ID of the barter.vg item (e.g. game or DLC) |

## Response
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | number | The ID of the barter.vg item (e.g. game or DLC) |
> | `redirect` | `TODO` | `TODO` |
> | `source_id` | number | The [source ID](https://github.com/bartervg/barter.vg/wiki/ID-List#source) |
> | `source_name` | string | The [source value/name](https://github.com/bartervg/barter.vg/wiki/ID-List#source) |
> | `source_profile` | string | The URL of the source page<br />`TODO: Is it always a URL?` |
> | `sku` | number | The internal ID used by the source (e.g. appid for Steam) |
> | `title` | string | The main title of the barter.vg item |
> | `title_locked` | number | `TODO` |
> | `title_formatted` | string | The formatted title of the barter.vg item |
> | `title_alt` | string | The alternative title of the barter.vg item |
> | `title_alt_locked` | number | `TODO` |
> | `title_extra` | string | The additional title of the barter.vg item, if any |
> | `item_type` | string | The type of the barter.vg item (e.g. `Game`) |
> | `item_type_locked` | number | `TODO` |
> | `is_tradable` | number | `TODO` |
> | `sync_with_store` | number | `TODO` |
> | `bundles_available` | number | `TODO` |
> | `bundles_packages` | number | `TODO` |
> | `bundles_rebundled` | number | `TODO` |
> | `bundles_notcounted` | number | `TODO` |
> | `bundles_all` | number | `TODO` |
> | `giveaway_count` | number | `TODO` |
> | `steamgifts_cv` | number | `TODO` |
> | `tradable` | number | `TODO` |
> | `wishlist` | number | `TODO` |
> | `library` | number | `TODO` |
> | `blacklist` | number | `TODO` |
> | `revoked` | number | `TODO` |
> | `updated` | number | `TODO` |
> | `base_item_id` | number | `TODO` |
> | `release_date` | number | `TODO` |
> | `year` | number | `TODO` |
> | `month` | number | `TODO` |
> | `day` | number | `TODO` |
> | `is_free` | number | `TODO` |
> | `price` | number | `TODO` |
> | `price_high` | number | `TODO` |
> | `price_low` | number | `TODO` |
> | `price_euro` | number | `TODO` |
> | `price_euro_high` | number | `TODO` |
> | `price_euro_low` | number | `TODO` |
> | `price_ruble` | number | `TODO` |
> | `price_ruble_high` | number | `TODO` |
> | `price_ruble_low` | number | `TODO` |
> | `price_yuan` | number | `TODO` |
> | `price_yuan_high` | number | `TODO` |
> | `price_yuan_low` | number | `TODO` |
> | `price_updated` | number | `TODO` |
> | `owners` | number | `TODO` |
> | `owners_min` | number | `TODO` |
> | `owners_max` | number | `TODO` |
> | `owners_variance` | number | `TODO` |
> | `players` | number | `TODO` |
> | `players_variance` | number | `TODO` |
> | `recent_players` | number | `TODO` |
> | `recent_players_variance` | number | `TODO` |
> | `score_rank` | number | `TODO` |
> | `player_count` | number | `TODO` |
> | `player_count_daily` | number | `TODO` |
> | `player_count_weekly` | number | `TODO` |
> | `player_count_monthly` | number | `TODO` |
> | `player_count_hidden` | number | `TODO` |
> | `user_reviews_positive` | number | `TODO` |
> | `user_reviews_total` | number | `TODO` |
> | `user_reviews_all` | number | `TODO` |
> | `win` | number | `TODO` |
> | `windows` | number | `TODO` |
> | `mac` | number | `TODO` |
> | `linux` | number | `TODO` |
> | `achievements` | number | `TODO` |
> | `achievements_counted` | number | `TODO` |
> | `achievements_distinct` | number | `TODO` |
> | `achievements_min` | number | `TODO` |
> | `achievements_max` | number | `TODO` |
> | `achievements_updated` | number | `TODO` |
> | `achievements_broken` | object | `TODO` |
> | `achievements_broken_updated` | number | `TODO` |
> | `cards` | number | `TODO` |
> | `cards_marketable` | number | `TODO` |
> | `page_status` | string | `TODO` |
> | `image_status` | number | `TODO` |
> | `trailer` | number | `TODO` |
> | `sites` | object | `TODO` |
> | `sites.:index` | object | `TODO` |
> | `sites.:index.url` | string | `TODO` |
> | `sites.:index.status` | number | `TODO` |
> | `steamgifts_cv_points` | number | `TODO` |
> | `credits` | object | `TODO` |
> | `credits.:index` | object | `TODO` |
> | `credits.:index.name` | string | `TODO` |
> | `credits.:index.id` | string | `TODO` |
> | `credits.:index.role` | string | `TODO` |
> | `genres` | object | `TODO` |
> | `genres.:genre_id` | object | Key `:genre_id` is the [genre ID](https://github.com/bartervg/barter.vg/wiki/ID-List#genre) |
> | `genres.:genre_id.name` | string | The [genre value/name](https://github.com/bartervg/barter.vg/wiki/ID-List#genre) |
> | `genres.:genre_id.warn` | string | `TODO` |
> | `genres.:genre_id.description` | string | `TODO` |
> | `genres.:genre_id.id` | number | The [genre ID](https://github.com/bartervg/barter.vg/wiki/ID-List#genre) |
> | `genres.:genre_id.row_id` | number | `TODO` |
> | `genres.:genre_id.ordering` | number | `TODO` |
> | `itad` | object | `TODO` |
> | `itad.override` | string | The slug used by [IsThereAnyDeal](https://isthereanydeal.com/) |
> | `itad.type` | number | `TODO` |
> | `itad.modified` | number | [Unix time number](https://en.wikipedia.org/wiki/Unix_time) of last modification<br />`TODO: Of what exactly?`  |
> | `users` | object | `TODO` |
> | `users.:collection_id` | object | `TODO` |
> | `users.:collection_id.:user_id` | object | `TODO` |
> | `users.:collection_id.:user_id.line_item_id` | number | `TODO` |
> | `users.:collection_id.:user_id.item_type` | string | `TODO` |
> | `users.:collection_id.:user_id.extra` | number | `TODO` |
> | `users.:collection_id.:user_id.type` | string | `TODO` |
> | `users.:collection_id.:user_id.user_id` | number | `TODO` |
> | `users.:collection_id.:user_id.steam_persona` | string | `TODO` |
> | `users.:collection_id.:user_id.steam_id64` | number | `TODO` |
> | `users.:collection_id.:user_id.steam_id64_string` | string | `TODO` |
> | `users.:collection_id.:user_id.region` | number | `TODO` |
> | `users.:collection_id.:user_id.language` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_unowned` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_tradable` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_library` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_achievements_or_cards` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_achievements` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_cards` | number | `TODO` |
> | `users.:collection_id.:user_id.avoid_givenaway` | number | `TODO` |
> | `users.:collection_id.:user_id.avoid_bundles` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_rating` | number | `TODO` |
> | `users.:collection_id.:user_id.wants_steam_only` | number | `TODO` |
> | `users.:collection_id.:user_id.avoid_dlc` | number | `TODO` |
> | `users.:collection_id.:user_id.windows` | number | `TODO` |
> | `users.:collection_id.:user_id.mac` | number | `TODO` |
> | `users.:collection_id.:user_id.linux` | number | `TODO` |
> | `users.:collection_id.:user_id.max_items_per_offer` | number | `TODO` |
> | `users.:collection_id.:user_id.expire_min_from` | number | `TODO` |
> | `users.:collection_id.:user_id.expire_min_to` | number | `TODO` |
> | `users.:collection_id.:user_id.offer_enforcement` | number | `TODO` |
> | `users.:collection_id.:user_id.tag_names` | object | `TODO` |
> | `users.:collection_id.:user_id.tag_names.335` | string | `TODO` |

## Example
```
GET https://barter.vg/i/1/json
```
```json

```