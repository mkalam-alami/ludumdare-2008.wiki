Here's the database reference for the custom LD tables.

> Note: There's indeed no table to hold **competition information**. Events are only known in the database through "cid"s; their data is mostly held by the [[[compo2]|Compo2 shortcode documentation]] shortcode embedded in Wordpress pages.

## Summary

* [Compo2 plugin tables](#compo2_plugin_tables)
  * [c2_entry](#c2_entry)
  * [c2_rate](#c2_rate)
  * [c2_comments](#c2_comments)
  * [c2_cache](#c2_cache)
* [(Old) Compo plugin tables](#old-compo-plugin-tables)

## Compo2 plugin tables

### c2_entry

Holds the game entries.

Key | Description
--- | -----------
`id` | Comment id
`cid` | Event id
`to_uid` | User id
`title` | Game name
`notes` | Game description
`links` | Blob. Stores the links as an array.
`results` | Blob. Array caching the averaged ratings of the game (one key per category).
`active` | 0 or 1. Is 0 if the entry is still incomplete for submission.
`shots` | Blob. Array listing paths to the game screenshots.
`disabled` | 0 or 1. Is 1 if the entry was manually disabled by an admin.
`rate_in` | The number of ratings the game got.
`rate_out` | The number of other games the game author rated.
`ts` | Entry creation date.
`stamp` | Entry last modified date.
`is_judged` | 0 or 1. Is 0 if the game entered in a non-judged submission type. Always set to 1 for the main events.
`etype` | Submission type. "compo" or "jam" in main events.
`get_user` | Blob. Array containing a copy of the game author info.  ```keys = ("display_name",  "user_nicename", "user_email")``` ("user_nicename" is the string used to build the user profile URL)
`settings` | Blob. Array holding various settings. ```keys = ("NSFW", "NSFL", "ANONYMOUS", "EMBED":{"width","height","url","fullscreen","nocontrols")``` ("nocontrols" is a removed setting that allowed to disable the buttons below the embed ; "NSFW" is not for kids, "NSFL" may be offensive)
`rules_ok` | *(unused)*
`data` | *(unused)*


### c2_rate

Holds the game ratings.

Key | Description
--- | -----------
`cid` | Event id
`to_uid` | User id (the one who made the entry)
`from_uid` | User id (the one who rated the entry)
`data` | Blob. Array listing the ratings (one key per category).
`comments` | Text, but in practice evaluates to just 0 or 1. Is 1 is the rating user commented on the game.

### c2_comments

Holds the comments appearing below the game entries.

Key | Description
--- | -----------
`id` | Comment id
`cid` | Event id
`to_uid` | User id (the one who made the entry)
`from_uid` | User id (the one who posted the comment)
`content` | Actual comment
`ts` | Comment date
`get_user` | Blob. Array containing a copy of the commenter info.  ```keys = ("display_name",  "user_nicename", "user_email")``` ("user_nicename" is the string used to build the user profile URL)

### c2_cache

Used to store both cached pages (see `plugins/compo2/compo2.php`) in general, and specific HTML snippets. The later are listed below.

> Note: The event rankings are indeed never stored except in these HTML blocks. Each time one of these blocks is built, the rankings are actually recomputed from the game ratings. So yeah, caching makes sense!

Key format | Description
---------- | ----------
`get_results:$uid` | The final results for a game on the entry page. `$uid` is the game author. Managed by `compo/plugins/compo2/results.php`.
`results_top:$cat` | The top 100 games for each category. `$cat` is the name of the category. Managed by `compo/plugins/compo2/results.php`.
`results_results:$more` | The HTML block displaying the results summary. `$more` is 0 or 1 according to whether the page should display the top 5 or top 25 games on each cateory. Managed by `compo/plugins/compo2/results.php`.
`_compo2_preview:$etype:$q:$start` | The game list displayed in the entries browser. `$etype` is the entry type (compo/jam), `$q` is the search query, `$start` is the starting result for pagination. These cache entries expire every 5 minutes. Managed by `compo/plugins/compo2/preview.php`.

In case you're wondering, all cache entries actually have 2 keys: the competition id ($cid) and the actual key as listed above. See the [[Compo2 developer documentation|Compo2 developer documentation#utility-functions]] for the cache API.

## (Old) Compo plugin tables

These tables are mostly managed by the "compo" plugin (not "compo2"). Except for the trophies, that still work, most data is just here for displaying old competitions results.

* (wp_)compo_trophy: Trophies
* (wp_)compo_rate: Old competition results
* (wp_)compo_vote: Old competition votes