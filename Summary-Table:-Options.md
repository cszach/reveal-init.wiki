Contemporary options
--------------------

The following table displays options (along with their descriptions) available
in the latest stable release of `reveal-init`.

|   Option   |Long option|Input denotation|Description|
|    :--:    |      :--:     |:---:|---|
|`-h`<br/>`?`|   `--help`    |      |Display help information.|
|    `-v`    |  `--version`  |      |Display program's version.|
|    `-d`    |               | DIR  |Use _DIR_ as `$REVEAL_PATH` (temporarily).|
|            |    `--git`    |      |Initiate the Reveal.js project as a Git repository.|
|    `-t`    |   `--title`   |TITLE |Set _TITLE_ as the slide deck's `<title>`.|
|    `-f`    |   `--theme`   |THEME |Import theme by copying `$REVEAL_PATH/css/theme/THEME`. Special values:<br><ul><li>`all`: Import all themes</li><li>`-`: Do not import theme</li></ul>|
|            |`--plugin`<br>`--plugins`|PLUGINS|Import plugins. _PLUGINS_ is a list of plugins to use. Each plugin's name should be separated by a space and and the list must be ended with a hyphen ("-").|
|            |  `--header`   |HEADER|Create the first slide and add a heading 1 to it with _HEADER_ as the heading's inner HTML. If _HEADER_ is "\_TITLE", make _HEADER_ the same as _TITLE_ (specified as a value to option `-t` or `--title`).|
|    `-n`    |               | NUM  |Create _NUM_ empty horizontal slides (_NUM_ must be a whole number).|
|            | `--short-tab` |      |Use 2-space tabs in `index.html`.|
|            | `--long-tab`  |      |Use 4-space tabs in `index.html` (default).|

Obsolete options
----------------

These options are absent in the latest stable release of `reveal-init`, but are
available in older versions.

|   Option   |Long option|Input denotation|Description|
|    :--:    |      :--:     |:---:|---|
||`--help-page`||View the help information in the `less` pager program. **_Obsolete since version 1.1 RC._**|
