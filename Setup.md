## Pre-requisites

* Wordpress 4.4.2 archive ([download here](https://wordpress.org/download/release-archive/))
* Apache/MySQL/PHP
* _[Optional]_ Linux with ImageMagick installed (used for some game entry thumbnails)
* _[Optional]_ ACPu PHP module for in-memory caching.

## Setting up the web server

1. Clone the sources
1. Configure Apache to serve the repository root
1. Unzip the Wordpress files into the `compo/` folder
1. Create your `ludumdare` MySQL database and credentials
1. Run the Wordpress setup by browsing to `http://localhost/compo`
1. Once Wordpress is up and running, open a terminal in your `compo/` folder and run:
  * _Linux_: `mv wp-content wp-content.bak && ln . wp-content -s`
  * _Windows_: `move wp-content wp-content.bak && mklink /J wp-content .`
1. Create a `compo2` folder under `compo/`.

## Configuring the Wordpress site and other details

We're not done yet, it's time to click around a little bit:

1. Browse to the Wordpress administration at http://localhost/compo/wp-admin
1. In **Appearance > Themes**, activate the Ludum Dare theme.
1. In **Plugins**, you'll see a lot of custom plugins. Enable everything except 'LDJam'.
1. In **Settings > General**, enable "Anyone can register" and set the new user default role to "Contributor".
1. In **Settings > Discussion**, uncheck "Email me whenever" checkboxes, plus "Before a comment appears > Comment author must have a previously approved comment".
1. In **Settings > Permalinks**, choose the "Day and name" settings.
1. In **Settings > I Like Dare**, uncheck "Automatic display > On all posts".
1. Download the "http://ludumdare.com/_.png" file and put it at the root of your website (not `/compo`, `/`).
1. Finally, the installation script for the main plugin is slightly outdated. Complete it by executing the following code on your MySQL database:

```
alter table c2_entry add settings blob;
alter table c2_entry add stamp datetime;
```

At this point you finally have a working Ludum Dare website! Except it looks like a plain old blog. Not fun.

## Your first Ludum Dare event

* Create a new page called `ludum-dare-42` and paste the following shortcode into it: `[compo2 state="active"]`.
* Publish and view the page, you should now see the "Submit game" form :)

To better understand how to manage an event, see [[Running a contest]].

## [Optional] Customizing the pages and menus

> Note: We're only going to tweak the side bar and add some bits and pieces of HTML, to better mirror the live website. None of it is required to run an actual Ludum Dare competition.

* Create a new page called `status`. In text mode, paste the code from [[Sample status page]] into it. Publish it, and notice how it's automatically imported in the website header.
* Let's have the sidebar match the website a bit. First, install the **Enhanced Text Widget** plugin. Then go to the **Appearance > Widgets** menu, and set up the widgets you need. The actual widgets from the live website go like this:
  * Twidget
  * Enhanced Text Widget, empty (for spacing)
  * Enhanced Text Widget, with the search form (get the code at [[Sample search widget]])
  * Enhanced Text Widget, with the big links (get the code at [[Sample links widget]])
  * Enhanced Text Widget, empty (for spacing)
  * Enhanced Text Widget, with the Twitter feed
  * Steam Widget
  * Enhanced Text Widget, empty (for spacing)
  * Enhanced Text Widget, with the donations info _(CSS Classes = "thickbox")_
  * Enhanced Text Widget, with the recent events list
  * Enhanced Text Widget, with the latest keynote _(CSS Classes = "thickbox")_
  * Enhanced Text Widget, with some technical stuff ("What is this?")

## Troubleshooting 

### For some reason Git keeps showing Power.png/Power.svg as edited

As explained [here](http://stackoverflow.com/a/2016426), problems arise when you're on a case insensitive file system (like on Windows) but try to checkout two files only differing in case through Git. On this repo two occurences of this:

```
compo/plugins/compo2/art/Power.png and compo/plugins/compo2/art/power.png
compo/themes/ludum/ld2014/Power.svg and compo/themes/ludum/ld2014/power.svg
```

There's not much you can do unless submitting (from Linux) a fix to rename the files and their references.