# Changelog ##

## 1.3.0 - 2 Dec 2026
* Allow Loco Translate 2.8.9+ to save translations when the content directory is outside ABSPATH.
* Since Loco Translate 2.8.9, the "fs_basedir" and "fs_writedir" settings resolve relative paths against ABSPATH, with '' (ABSPATH) and 'wp-content' as defaults. On Bedrock or wp-skeleton layouts, where wp/ and the content directory are siblings, every save failed with "Write access to ... is disallowed by the plugin settings".
* Force these settings on the `loco_settings` action with absolute paths: read ABSPATH and WP_CONTENT_DIR, write only in WP_LANG_DIR. Standard layouts are left untouched.
* Add the `bea_fix_loco_translate_filesystem_paths` filter to change the forced paths, or return an empty array to opt out.
* Document compatibility tested with Loco Translate 2.8.9.
* Bump plugin version to 1.3.0.

## 1.2.1 - 1 Jun 2026
* Add GitHub Actions workflows for CI tests and WordPress.org deployment.
* Enable manual workflow runs with workflow_dispatch and tag validation for releases.
* Bump plugin version to 1.2.1.

## 1.2.0 - 1 Jun 2026
* Update plugin wording with a neutral and professional tone.
* Bump plugin version to 1.2.0.
* Mark as tested up to WordPress 7.0.0.
* Document compatibility tested with Loco Translate 2.8.4.

## 1.1.1 - 27 Jul 2018
* Decrease php requirement to PHP5.4

## 1.1.0 - 4 Jun 2018
* WordPress plugin.
* First version of the plugin.
* Finish readme.
* Add composer.json.
* Init plugin.
