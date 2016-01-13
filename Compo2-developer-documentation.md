## Summary

* [Files overview](#files-overview)
* [Utility functions](#utility-functions)

## Files overview

General scripts | &nbsp;
------------- | -------------
`compo2.php` | **Entry point of the plugin**. It imports the other PHP files. It also:<br />- Provides various utility functions<br />- Enables a simple page caching system (disabled for logged users), with pages stored in the `c2_cache` table<br />- Handles configuration of the various hooks to Wordpress.
`install.php` | **Install scripts**. Makes the SQL calls required to create/update the database to the latest version.
`main.php` | **Shortcode handling.** The `main.php` script handles the `[compo2]` shortcode and its parameters, routing the logic to the different pages according to the competition status and the requested URL.

Competition views | &nbsp;
------------- | -------------
`active.php` | **Entry submission views**<br />`_compo2_active_form` Entry submission form.<br />`_compo2_active_save` Small page that saves your entry and tells you if saving worked or not.
`rate.php` | **Rating mode views**<br />`_compo2_rate_list` Listing of all game entries during the rating phase, also displaying the ratings you gave to others.<br />`_compo2_rate_rate` Game entry page that allows you to rate the game (includes the matching `preview.php` view).<br />`_compo2_rate_submit` Not a view, but saves your rating submission then redirects you to the game listing.<br />**Scoring logic**<br />`_compo2_rate_io_calc` Computes the amount of times the user rated/got rated for an entry.<br />`_compo2_rate_recalc` Computes the score of a game entry.
`results.php` | **Results views**<br />`_compo2_results_results` Succinct lists of the 5 (or 25) top games in each category.<br />`_compo2_results_top` Nicely formatted lists of the 100 games in one category (usually Overall).<br />**Scoring logic**<br />`_compo2_get_results` Computes the rankings of all entries.
`preview.php` | **Game entry views**<br />`_compo2_preview` Listing of all game entries.<br />`_compo2_preview_show` The game entry page.<br />`_compo2_results_ratings` Not a view, but builds the results block (ratings + rankings) to be included in the game entry page.
`admin.php` | **Administration views**<br />`_compo2_admin_recalc`Rebuilds the competition results.<br />`_compo2_admin_resetcache` Resets the in-DB caching for a competition.<br />`_compo2_admin_get_user` refreshes cached user data on the entry pages.
`misc.php` | **Misc views**<br />`_compo2_misc/_compo2_misc_links` Secret view listing all the links from a competition (try adding _?action=misc_links_ to a compo page!)<br /> `compo2_theme_author` : Generates the "Entries" block on the user profile pages.



Other scripts | &nbsp;
------------- | -------------
`closed.php` | Special routing file that is used when a compo has the `closed` status (used for MiniLDs mostly, where there's no ratings). 
`mike.php` | PoV's dirty little secrets. Holds the "On Now" block displayed during competitions (`c2_navigation`), and a function (`_compo2_mike_cron`) that can be used by an admin to refresh Coolness/Votes by browsing `?admin=1&action=cron` *(might be unused)*.
`fcache.php` | *Unused.* Was used to cache pages much more heavily (and by using the filesystem) when the server got overloaded.

## Utility functions

Here's a list of general use functions provided by `compo2.php` *(not exhaustive)*.

SQL queries functions | &nbsp;
------------- | -------------
`compo2_query($sql,$param)`  | Makes parameterized and escaped SQL queries.
`compo2_insert($table,$e,$key="id")` | Makes an insert SQL query to $table with keys/values picked from the $e array. Returns the value of the $key column.
`compo2_update($table,$e,$key="id")` | Makes an update SQL query to $table with keys/values picked from the $e array. Returns the value of the $key column.
`compo2_entry_load($cid,$uid)` | Fetches the data for a game entry (`c2_entry` table), with an in-memory cache for performance.


Thumbnail generation functions | &nbsp;
------------- | -------------
`c2_thumb( $filename, $out_width, $out_height, $crop = true, $useifequal = false, $image_ext="jpg", $quality=90)`  | Generates game entry thumbnails using PHP's GD module.
`compo2_thumb($_fname,$width,$height,$itype="jpg",$quality=85)` | Generates game entry thumbnails using `/usr/bin/convert` *(probably deprecated, but still used)*.

Caching functions | &nbsp;
------------- | -------------
`compo2_cache_write($cid,$name,$data)` | Stores some data to cache, according to a competition ID ($cid) and an arbitrary $name. Mostly useful to cache HTML. The naming convention for $name is "feature:param1:param2".
 `compo2_cache_read($cid,$name,$ts=-1)` | Retrieves cached data, according to a competition ID ($cid), an arbitrary $name, and an optional max *age* in seconds ($ts).

Misc functions | &nbsp;
------------- | -------------
`compo2_log($fnc,$tm,$msg="")` | Logging/performance profiling tool, taking as params a logger/function name ($fnc), a timestamp ($tm) and a message ($msg). To display the log, uncomment the "red logging" code block at the bottom of `compo/plugins/compo2/main.php`.
`compo2_calc_coolness($votes,$total)` | Compute the famous Coolness value according to the number of rated entries and the total entries for the competition.
 `compo2_select($k,$r,$v)` | Builds a dropdown named $k, with options/labels picked from the $r array, and with the $v value marked as selected.