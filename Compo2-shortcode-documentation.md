The `[compo2]` shortcode is used to manage all events (main competitions, MiniLD, etc.). Here's how it works.

## Shortcode examples

Your typical compo shortcode looks like the one below. You'll see a couple strange attributes, because we need to support various events like the MiniLDs, but also the older competitions that had different categories, different rules and even different divisions (Compo, Jam, etc.).

```
[compo2 state="active" init="1" divs="compo;jam" ratedivs="compo;jam" compo_cats="Overall;Innovation;Fun;Theme;Graphics;Audio;Humor;Mood" compo_title="48 Hour Compo" compo_summary="I worked solo, created all my code and assets in 48 hours, and have included source (<a href='/compo/rules'>Compo Rules</a>)" jam_cats="Overall(Jam);Innovation(Jam);Fun(Jam);Theme(Jam);Graphics(Jam);Audio(Jam);Humor(Jam);Mood(Jam)" jam_title="Jam" jam_summary="Anything goes in the Jam, but we ask that you opt-out of Graphics and Audio if you didn't make them, or didn't make them within the 72 hours"]
```

## Main attributes

* `state` State of compo. Possible states: "active", "rate", "results", "closed"
  * **active** - You can submit games
  * **rate** - You can rate games
  * **results** - Competition is over, you can see the results
  * **closed** - Competition is over without a rating phase (e.g. MiniLD)
* `init` Set to **"1"** to set up divisions manually, set to "0" to use the old "Compo" and "Gamejam" divisions. 
* `divs` A semi-colon delimited list of the divisions in this contest. Usually **"compo;jam"**.
* `ratedivs` A semi-colon delimited list of divisions for which rating is enabled.
* `opendivs` An optional, semi-colon delimited list of divisions that can be joined at this time. When the compo goes into rate mode, set this to "jam".
* `locked` Should be 0 or 1. If set to 1, it will stop users from adding new entries. Existing users can still edit their existing entries. This setting restricts users from changing their division as well. Typically set to 1 once the jam "submission hour" has passed by.

For each custom "division" set in `divs`:

* `DIV_cats` Should be a semi-colon delimited list of voting categories. Currently **"Overall;Innovation;Fun;Theme;Graphics;Audio;Humor;Mood"** (add "(Jam)" suffixes for the jam categories)
* `DIV_title` Title of the division ("48 Hour Compo", "Jam"...)
* `DIV_summary` Summary / Rules: A description of the division rules, to be displayed in the entry submission form. May include HTML that uses single quotes, so you can link to more detailed information.

## Advanced attributes

These properties are mostly useful to customize old competitions.

* `topcat` The voting category that will show the top entries, default is "Overall".
* `calc_droplow` Number of lowest ratings to be dropped per entry before calculating an average. Default is 0.
* `calc_drophigh` Number of highest ratings to be dropped per entry before calculating an average. Default is 0.
* `calc_reqvote` Number of votes required to calculate an average. Default is 5. It can be useful to lower this to 1 for testing purposes.
* `pubvote` Should be set to 1 if the public (non-entrants) can vote.
* `gamejam` Should be set to 1 to enable the "Jam" mode. Ignored if `init` is not set to 0.
* `cats` List of judging categories, with ";" as the separator. Ignored if `init` is not set to 0.

## Unused attributes

`jcat`, `compo_link`
