> Note: This doc skips a few things, such as the creation of Wordpress categories, or the update of the "status" page. It mostly focuses on just making the compo work.

## Summary

* [Theme voting](#theme-voting)
* [Starting the contest](#starting-the-contest)
* [Switching to rating mode](#switching-to-rating-mode)
* [Switching to results mode](#switching-to-results-mode)
* [Administration](#administration)
* [Troubleshooting](#troubleshooting)

## (Theme voting)

Ludum Dare switched to the new website for theme voting (see [povrazor/dairybox](https://github.com/povrazor/dairybox) for setup instructions). Until there's some documentation for the theme mini-site, here's a few tips:
* The sources for theme voting are in `public-theme`. With Dairybox, the URL is http://192.168.48.48:8082/
* At the time of this docs, managing the progress of the theme voting is done by tweaking some constants in the PHP files. There's also a admin script in the `script/` folder.

## Starting the contest

* Create and publish the competition page (e.g. "ludum-dare-42"), with just a Compo2 shortcode inside (see also see [[Compo2 shortcode documentation]]). Here's an example you can use:

```
[compo2 state="active" init="1" divs="compo;jam" opendivs="compo;jam" calc_reqvote="1" compo_cats="Overall;Innovation;Fun;Theme;Graphics;Audio;Humor;Mood" compo_title="48 Hour Compo" compo_summary="I worked solo, created all my code and assets in 48 hours, and have included source (<a href='/compo/rules'>Compo Rules</a>)" jam_cats="Overall(Jam);Innovation(Jam);Fun(Jam);Theme(Jam);Graphics(Jam);Audio(Jam);Humor(Jam);Mood(Jam)" jam_title="Jam" jam_summary="Anything goes in the Jam, but we ask that you opt-out of Graphics and Audio if you didn't make them, or didn't make them within the 72 hours"]
```

* The theme/event is announced through the header "[[status|Sample status page]]" page **AND** a hard-coded block that will appear above posts. To edit the latter, open `themes/ludum/index.php` and uncomment the block calling the `c2_navigation()` function. To ease your testing you can change it to:

```
c2_navigation(
	"ludum-dare-42",
	"Ludum Dare 42",
	"/compo/ludum-dare-42"
);
```

## Switching to rating mode

* Edit the competition page and set `state="rate" ratedivs="compo;jam" locked="1" opendivs=""`

> Note: during the real competition, these changes are made more progressively to take in account the different duration of the Compo & Jam divisions, the submission hour, etc.

## Switching to results mode

* Browse to `?admin=1&action=recalc`. This will force the site to recalc the results.
* Browse to `?admin=1&action=results` to view the results.
* Browse to `?admin=1&action=results&more=1` to view the full results.
* Browse to `?admin=1&action=top` to view the "top" results. You can also browse "top" views for each category (including "Overall(Jam)" by clicking from the main results page.

> Note: In practice, an admin *HAS* to browse all of these pages to build up the cache (since for thousands of participants, they take quite some time to generate).

* Edit the competition page and set `state="results"`.
* Open `themes/ludum/index.php` and comment back the block calling the `c2_navigation()` function.
* The result links are normally shared through a blog post. You can get a sample at [[Sample results post]].

## Administration

### Moderating the compo

As an admin, you have access to various admin links that let you:
* Edit any game entry.
* Disable any game entry (see the "Disabled" toggle at the bottom of an "ADMIN EDIT" page).
* Moderate new posts and users. Everytime a new user makes a new post, you can see these posts on the main page, with some moderation links on top:
  * To promote (to the Author role) or quarantine the user
  * To publish or remove the post

You can also add "?admin=1" to the end of the home page URL for instance, to access quick moderation links.

### Monitoring the compo progress

As an admin, you can at any time access pages that users can't normally see, like the results pages.

* `?admin=1&action=results&cache=0` See compo results by category
* `?admin=1&action=top&cache=0` See top Compo results
* `?admin=1&action=top&cat=Overall(Jam)&cache=0` See top Jam results

## Troubleshooting

### I can't submit a game!

Make sure the user powering Apache can write in/create the `compo/compo2` folder used to store screenshots.

### My `calc_*` params aren't taken in account!

If you change `calc_droplow, calc_drophigh, calc_reqvote` during the competition, you must access `?admin=1&action=recalc` to recalculate the results of the competition to reflect those changes.
