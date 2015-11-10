# Content
1. `version` Info of current [cudax_lib version](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#version).
2. `get_opt` [Get](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#get_opt) value of option from overrided options def<=user<=lexer<=file
3. `set_opt` [Add/Update/Remove](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#set_opt) value of option from overrided options def<=user<=lexer<=file

#### version
* Py-function, only for plugins.
* `version()` Return string likes "0.9.9 2015-12-31"

#### get_opt
* Py-function, only for plugins.
* `get_opt(path, def_value=None, lev=CONFIG_LEV_ALL, ed=ed)`
  * Return overrided value of option or `def_value`.
  * `path` Simple value (e.g. "tab_size") or "/"-separated path inside JSON tree.
  * `def_value` For return if no such option.
  * `lev` Constant from list 
    * `CONFIG_LEV_ALL` Get most overrided value. 
    * `CONFIG_LEV_DEF` Get value from `default.json`.
    * `CONFIG_LEV_USER` Get overrided value from `user.json`. 
    * `CONFIG_LEV_LEX` Get overrided value from `lexer <LEXER>.json`. 
    * `CONFIG_LEV_FILE` Get overrided value from current editor properties (`ed.get_prop`).
* _Overrided value_ means than if no setting at some level than use upper level: def<=user<=lexer<=file
* Editor properties (level `CONFIG_LEV_FILE`) havent all options from `default.json` but only these:
  * `tab_size`
  * `tab_spaces`
  * `wrap_mode`
  * `unprinted_***`
* `CONFIG_LEV_ALL` is same as `CONFIG_LEV_FILE`.
* From `user.json` (level `CONFIG_LEV_USER`) and from `lexer <LEXER>.json` (level `CONFIG_LEV_LEX`) you can ask more options than from `default.json` (level `CONFIG_LEV_DEF`). New options can be added with `set_opt` or with direct editing.

#### set_opt
* Py-function, only for plugins.
* `set_opt(path, value, lev=CONFIG_LEV_USER, ed=ed)`
  * Add or update value for the path (if `value is not None`).
  * Remove value for the path (if `value is None`).
  * Return `value` or `None` if fail.
  * `path` Simple value (e.g. "tab_size"). _Complex path isnt supported yet._
  * `value` New value or (if `None`) the sign for removing.
  * `lev` Constant from list 
    * `CONFIG_LEV_USER` Modify file `user.json`. 
    * `CONFIG_LEV_LEX` Modify file `lexer <LEXER>.json`. 
