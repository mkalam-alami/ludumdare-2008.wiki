![](https://raw.githubusercontent.com/mkalam-alami/ludumdare-2008/master/theme/slaughter.gif)

A theme slaughter mini-site is available in the "/theme" folder of this repo.

## Requirements

* PHP with (optional) the APCu module enabled
* MySQL

## Set up

* Comment the `if (!isset($_GET['shite'])) {` block at the top of `index.php`.
* Grab the code to init the database a few lines below, and run it.
* Copy `settings-example.php` to `settings.php` and edit the credentials.

## Filling the database with themes

* Manually through any MySQL client works fine for testing.
* Using a list: Pick for instance any TXT file from the `theme/Results` folder, and use Regexps with your favorite editor to turn them into INSERT commands:
  * Replace `"` with `\\"`
  * Replace `^` with `INSERT INTO themes SET theme = "`
  * Replace `$` with `";`

## Administration

* Browse `/theme/?shite` to view the slaughter results.
* Use `log.txt` to monitor slaughter progress and detect abusive IPs.
* Use `ban.txt` to store a list of IPs to ban, one IP per line.

## FAQ

* Q: What does slaughter do compared to a simple downvote?
  * A: Slaughter is basically a triple downvote.
* Q: My vote isn't accepted the second time?
  * A: A vote can only be accepted every 20s for a given theme.
* Q: The stats are outdated
  * A: Stats are only updated every 10 minutes, thanks to APCu caching