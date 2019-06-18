This page covers issues a developer might run into when adding features and also guidelines for contributing.

### Contribution guidelines
Lasagna adheres to PEP8 and commits should be passed through [Black](https://black.readthedocs.io/en/latest/). 
Preference is for commits to go to `development` and only merge commits into `master`. 
Exceptions to this are hings like modifications to the readme, changelog, or perhaps small bugfixes. 
Please avoid creating a branch per feature in this repository. 
If you wish to do this, please clone the repo, branch, make changes, then file a pull request into `development` or perhaps `master`. 

### How to add a plugin directory
Say you want a new sub-menu under "Plugins" called "awesome_plugins" and you want to bundle these with Lasagna:
* `mkdir lasagna/lasagna/plugins/awesome_plugins`
* `touch lasagna/lasagna/plugins/awesome_plugins/__init__.py`
* Add the new directory to `pluginPaths` in `lasagna_prefs.yml`
* Add your plugin to the new directory. It should have a file name ending in `_plugin.py`