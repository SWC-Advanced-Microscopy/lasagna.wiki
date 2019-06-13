This page covers issues a developer might run into when adding features

### How to add a plugin directory
Say you want a new sub-menu under "Plugins" called "awesome_plugins" and you want to bundle these with Lasagna:
* `mkdir lasagna/lasagna/plugins/awesome_plugins`
* `touch lasagna/lasagna/plugins/awesome_plugins/__init__.py`
* Add the new directory to `pluginPaths` in `lasagna_prefs.yml`
* Add your plugin to the new directory. It should have a file name ending in `_plugin.py`