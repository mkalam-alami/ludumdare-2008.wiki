# Cleanup tasks

* Remove all hard-coded `wp-content` references, to support `wp-config.php` configuration in the setup instructions
* Switch all thumbnails generation to the GD implementation (or is there a reason some are left to ImageMagick?)
