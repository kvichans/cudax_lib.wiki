# cudax_lib
**cudax_lib** is a library of preinstalled plugins for text editor [CudaText](https://github.com/Alexey-T/CudaText).

### Content
1. `Command.cmt_toggle_line_1st`    Plugin-command for [commenting line](https://github.com/kvichans/cudax_lib/wiki/#commandcmt_toggle_line_1st)
2. `Command.cmt_toggle_line_body`   Plugin-command for [commenting line](https://github.com/kvichans/cudax_lib/wiki/#commandcmt_toggle_line_body)
3. `Command.cmt_toggle_stream`      Plugin-command for [commenting from-to](https://github.com/kvichans/cudax_lib/wiki/#commandcmt_toggle_stream)
4. `Command.duplicate`              Plugin-command for [duplicate text](https://github.com/kvichans/cudax_lib/wiki/#commandduplicate)
5. `Command.config_menus`           Plugin-command for [change menu items](https://github.com/kvichans/cudax_lib/wiki/#commandconfig_menus)

See also [Functions for plugins](https://github.com/kvichans/cudax_lib/wiki/Functions-for-plugins)

#### Command.cmt_toggle_line_1st
* Plugin-command.
* Add or remove current lexer commenting sign at start for each selected lines.
* Options from `default.json` [for override at user/lexer]:
  * `"comment_save_column":false` If value is `true` then adding or removing of commenting sign will try to save other positions.
  * `"comment_move_down": true` If value is `true` and only one line changed then caret moves to next line.
* If many lines are selected (by long or vertical selection or by carets) the first gives the action (_commenting_ or _uncommenting_) for the others.
* Uncommenting removes the commenting sign not only at first position.
* Commenting (when many lines are selected) always adds the commenting sign at first position even if the sign exists.
* Double applying must gives the source text.

#### Command.cmt_toggle_line_body
* Plugin-command.
* Add or remove current lexer commenting sign before first non-blank char for each selected lines.
* Options from `default.json` [for override at user/lexer]:
  * `"comment_save_column":false` If value is `true` then adding or removing of commenting sign will try to save other positions.
  * `"comment_equal_column":false` If value is `true` and several lines are selected then most right shared column is used.
  * `"comment_move_down": true` If value is `true` and only one line changed then caret moves to next line.
* If many lines are selected (by long or vertical selection or by carets) the first gives the action (_commenting_ or _uncommenting_) for the others.
* Double applying must gives the source text.

#### Command.cmt_toggle_stream
* Plugin-command.
* Add or remove current lexer _open commenting sign_ and _close commenting sign_ at the bounds of selected text. 
* Options from `default.json` [for override at user/lexer]:
  * `"comment_full_line_if_no_sel":true` If value is `true` and no selection then current line will be [un]commented
  * `"comment_move_down": true` If value is `true` and no selection then caret moves to next line.

#### Command.duplicate
* Plugin-command.
* Duplicate selected text or (by option) current line. 
* Options from `default.json` [for override at user/lexer]:
  * `"duplicate_full_line_if_no_sel":true` If value is `true` and no selection then current line will be duplicated
  * `"duplicate_move_down": true` If value is `true` and no selection then caret moves to new line.

#### Command.config_menus
* Plugin-command.
* Change menu items by config file
* Options from `default.json` [for override at user/lexer]:
  * `"config_menus_from": ""` If value is not empty it's name of json-file into dir `settings`.
* Config file [format](https://github.com/kvichans/cudax_lib/wiki/Format-for-configure-menu).