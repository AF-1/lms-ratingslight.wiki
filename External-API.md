Ratings Light offers a few commands and notifications for external apps, plugins and applets. They are standard LMS requests, so they work with JSON-RPC (`POST http://<server>:9000/jsonrpc.js`), the LMS CLI and plugin code.

See also: [all plugins with an external API](https://github.com/AF-1/sobras/wiki/External-API-Overview)

The examples use JSON-RPC. The first element of `params` is the player ID. Use `-` for commands that do not need a player.

<br>

## Set a rating

| Command | Rating scale | Needs a player |
|---|---|---|
| `ratingslight setratingpercent` | 0 to 100 (integers), recommended | yes |
| `ratingslight setrating` | 0 to 5, half-star ratings like 3.5 are supported (use a decimal point, not a comma) | yes |
| `ratingslight setratingpercentnoclient` | 0 to 100 (integers) | no |

<br>

Parameters, in this order:

| Position | Name | Description |
|---|---|---|
| 1 | `track_id` | LMS track ID |
| 2 | `rating` | rating value on the scale of the command |
| 3 | `incremental` | optional, `+` or `-` |

The prefixes `track_id:`, `rating:` and `incremental:` are optional, but the order of the parameters is fixed.

<br>

Example, store a rating of 70 (3.5 stars) for the track with the ID 12345. Both commands do the same:

~~~json
{"id": 1, "method": "slim.request", "params": ["<player id>", ["ratingslight", "setratingpercent", "track_id:12345", "rating:70"]]}
{"id": 1, "method": "slim.request", "params": ["<player id>", ["ratingslight", "setrating", "track_id:12345", "rating:3.5"]]}
~~~

Without a player:

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["ratingslight", "setratingpercentnoclient", "track_id:12345", "rating:70"]]}
~~~

The result contains the new rating as stars (`rating`) and on the 0 to 100 scale (`ratingpercentage`):

~~~json
{"rating": 3.5, "ratingpercentage": 70}
~~~

<br>

### Incremental rating changes

Use `incremental` with `+` or `-` to add or subtract the rating value to or from the current rating of the track. The resulting rating is limited to the range 0 to 100.

Example, add 1 star to the current rating:

~~~json
{"id": 1, "method": "slim.request", "params": ["<player id>", ["ratingslight", "setratingpercent", "track_id:12345", "rating:20", "incremental:+"]]}
~~~

Example for the **KidsPlay** plugin. Map this command to a button on your Boom or Radio to decrease the rating of the current track by 1 star:

`ratingslight setratingpercent track_id:{CURRENT_TRACK_ID} rating:20 incremental:-;`
<br>

### Notes

- A rating of 0 means unrated.
- The result contains the value as stored, without rounding. `getrating` returns values rounded to half-star steps, see `rawratingpercentage` there.
- Invalid rating values are rejected and logged as errors.
- Only tracks that are part of the LMS library can be rated. Dead or moved tracks and remote tracks that are not part of an online library are rejected.
- Not available while a library scan is running. The rating is not changed and the response contains `scanning:1`. Players and Material show a short notice.

<br><br>

## Get a rating

`ratingslight getrating <track_id>` returns the rating of a track and its rating history, if available. It does not need a player.

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["ratingslight", "getrating", "track_id:12345"]]}
~~~

| Field | Description |
|---|---|
| `rating` | rating as stars (0 to 5) |
| `ratingpercentage` | rating on the 0 to 100 scale |
| `rawratingpercentage` | exact stored value on the 0 to 100 scale. Only included if it differs from `ratingpercentage`. |
| `lastrated` | time of the last rating change as Unix timestamp. Only included if known. |
| `previousrating` | rating before the last change as stars. Only included if known. 0 means the track was unrated. |
| `previousratingpercentage` | same as `previousrating` on the 0 to 100 scale |

<br>

Notes:

- Unrated tracks have a rating of 0.
- `rating`, `ratingpercentage` and the previous rating values are rounded to half-star steps. If the stored value is not a multiple of 10, e.g. 73, `rawratingpercentage` contains the exact value.
- To get the ratings of many tracks at once, use the standard queries `titles` or `songinfo` with `tags:R`. They return the rating, but not `lastrated` and `previousrating`. Only `getrating` provides those.
- While a library scan is running, this command returns the stored values (rating, previous rating, last rated) read from the persistent table, plus `scanning:1`. Treat the values as provisional: a rating of `0` can also mean the track has not been recorded yet. If the track ID is not found, only `scanning:1` is returned.

<br><br>

## Rate all tracks of an album

`ratingslight ratealbum <album_id> <rating> [unratedonly]` sets the rating of all tracks of an album. Available as an API call since version 3.2.0.

Parameters, in this order:

| Position | Name | Description |
|---|---|---|
| 1 | `album_id` | LMS album ID |
| 2 | `rating` | integer from 0 to 100. 0 means unrated. |
| 3 | `unratedonly` | optional, `1` rates only tracks that have no rating yet |

The prefixes `album_id:`, `rating:` and `unratedonly:` are optional, but the order of the parameters is fixed.

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["ratingslight", "ratealbum", "album_id:123", "rating:80"]]}
~~~

Result:

| Field | Description |
|---|---|
| `count` | number of tracks that were rated |
| `scanning` | `1` while a library scan is running. Nothing is rated then and `count` is 0. |

<br>

Notes:

- A player is optional. If you pass one, RL shows a message on that player (and in Material) when done.
- RL does not send rating change notifications for tracks rated this way. Reload the ratings of the album afterwards, e.g. with `titles` and `tags:R`.
- Unknown album IDs and invalid values return an error.
- Not available while a library scan is running. Returns `count:0` and `scanning:1`.

<br><br>

## Rated tracks

`ratingslight ratedtracks` returns the IDs of rated tracks for an artist, album, genre and so on. Use it to add entries like "Show rated tracks by this artist" or "Show rated tracks in this album" to your own context menus. Available since version 3.2.0.

| Parameter | Description |
|---|---|
| `objecttype` | required, one of `artist`, `album`, `genre`, `year`, `decade`, `playlist`, `composer`, `artistcomposer` |
| `objectid` | required, LMS ID of the object. For `year` and `decade` it is the year. A year within a decade is rounded down to the first year of the decade. |
| `trackid` | optional, ID of a track to exclude, e.g. the current track |
| `limit` | optional, maximum number of track IDs. Default is the menu limit from the RL settings, maximum is 200. |
| `countonly` | optional, set to `1` to return only the number of tracks |

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["ratingslight", "ratedtracks", "objecttype:album", "objectid:123", "trackid:456"]]}
~~~
<br>

Result:

| Field | Description |
|---|---|
| `count` | number of rated tracks, not limited by `limit` |
| `track_ids` | comma-separated track IDs, at most `limit`. Not included if `count` is 0 or with `countonly`. |
| `scanning` | `1` while a library scan is running. `count` is 0 then. |
<br>

Notes:

- A player is optional. If you pass a player ID, the virtual library of that player is applied.
- For `genre`, `year` and `decade` the track IDs are a random selection. For the other types the order is not defined.
- Missing or invalid parameters return an error.
- Not available while a library scan is running. Returns `count:0` and `scanning:1`.

<br>

### "Show rated tracks" or "Show *more* rated tracks"?

If you pass `trackid`, that track is excluded from `count` and `track_ids`. RL uses this in the context menu of a track. If the current track is itself rated, the entry for its artist, album or composer reads "Show **more** rated tracks by/in ...", because the list contains only the other rated tracks. If the current track is unrated, the entry reads "Show rated tracks by/in ...".

The API does not choose the wording. Check the rating of the current track (e.g. with `getrating`) and pick the text. In menus without a current track, omit `trackid` and use the plain wording. RL has no "more" variant for genre, year, decade and playlist.

The count excludes the current track, so the entry should be hidden if the current track is the only rated one.

<br>

Typical use:

1. Call `ratedtracks` with `countonly:1` to decide if the menu entry should be shown.
2. Call it without `countonly` to get the IDs.
3. Get the track IDs and fetch the track information you want to display from LMS, e.g. track title, artist, album and rating, (with the standard LMS `titles` query).
4. Show the list. Let the user play one track or all of them, play them next (insert) or add them to the end of the player's playlist (add).

<br><br>

## Virtual libraries

Ratings Light can create virtual libraries (VLs) for rated tracks. Apps with their own browse UI can use them as a filter for the standard LMS browse queries by passing `library_id:<id>` (e.g. `artists`, `albums`, `genres`, `titles`).

<br>

### Which VLs to show

RL registers only the VLs that the user enabled in the RL settings, and only if they contain tracks. An app should therefore offer exactly those RL VLs that the server lists. Query the list again whenever the app refreshes its browse data.

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["libraries"]]}
~~~

The result contains a `folder_loop` with an `id` and a `name` for each VL. The `name` is ready to display. It is in the server language and can carry a suffix if the user selected a source library for the RL browse menus.

The `id` is the internal LMS ID of the VL: the first 8 hex characters of the MD5 hash of the VL ID from the table below. The table lists the internal IDs for convenience, so you can simply compare the `id` values from existing (virtual) `libraries` with the `libraries id` column. No hashing is needed.

Pass the internal `id` as `library_id`. **Do not pass a `library_id` that is not listed.** LMS ignores unknown IDs and returns the unfiltered library.

Example, tracks of the VL "Top rated":

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["titles", 0, 100, "library_id:5865524a", "tags:alR"]]}
~~~

<br>

### VL IDs

| VL ID | `libraries` id | Tracks |
|---|---|---|
| RATINGSLIGHT_RATED | e814a540 | all rated tracks |
| RATINGSLIGHT_TOPRATED | 5865524a | rated at or above the "top rated" minimum rating from the RL settings |
| RATINGSLIGHT_EXACTRATING10 | 7fd61f8e | 0.5 stars |
| RATINGSLIGHT_EXACTRATING20 | a02bea42 | 1 star |
| RATINGSLIGHT_EXACTRATING30 | 5bd9fc54 | 1.5 stars |
| RATINGSLIGHT_EXACTRATING40 | b825c402 | 2 stars |
| RATINGSLIGHT_EXACTRATING50 | d7b04164 | 2.5 stars |
| RATINGSLIGHT_EXACTRATING60 | 4fa2f4d9 | 3 stars |
| RATINGSLIGHT_EXACTRATING70 | 85489d82 | 3.5 stars |
| RATINGSLIGHT_EXACTRATING80 | 4ec71e1d | 4 stars |
| RATINGSLIGHT_EXACTRATING90 | 07b22778 | 4.5 stars |
| RATINGSLIGHT_EXACTRATING100 | 089fe2a6 | 5 stars |

Without half-star VLs, only the full-star VLs (20, 40, 60, 80, 100) exist and half-star ratings are rounded up.

<br><br>

## Notifications

RL notifies about every rating change made with the set commands or the RL menus. Rating a whole album does not send notifications.

The payload is the same for both notifications:

| Position | Description |
|---|---|
| 1 | track URL |
| 2 | track ID |
| 3 | rating as stars (0 to 5, can be a half star) |
| 4 | rating on the 0 to 100 scale |
| 5 | MD5 hash of the track URL |
<br>

Subscribe to:

- plugins: `['ratingslight', 'changedrating']`
- applets: `/slim/ratingslightchangedratingupdate`
- CLI clients (port 9090) that sent `listen 1` receive the notifications like all others.