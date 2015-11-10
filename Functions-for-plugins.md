# Content
1. `version` Info of current [lib version](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#version).
2. `get_opt` [Get](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#get_opt) value of option from overrided options def<=user<=lexer<=file
3. `set_opt` [Add/Update/Remove](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins/_edit#set_opt) value of option from overrided options def<=user<=lexer<=file

#### version
* Py-function, only for plugins.
* `version()` Return string likes "0.9.9 2015-12-31"

#### get_opt
* Py-function, only for plugins.
* `get_opt(path, def_value=None, lev=CONFIG_LEV_ALL, ed=ed)`

#### set_opt
* Py-function, only for plugins.
* `set_opt(path, value, lev=CONFIG_LEV_USER, ed=ed)`