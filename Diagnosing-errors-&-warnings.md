Seeing warning or error messages? Even if it's a warning, `reveal-init` is
telling you that something has gone wrong and the program will fallback to the
safe option, which is probably something you don't want. Let's see how we can
deal with warnings and errors in `reveal-init`.

Warnings
--------

Select the warning message you are receiving to see the solution.

<details>
    <summary><code>--git: Git is not installed, option ignored</code></summary>

**Solution**

This means Git - a version control program - is either not installed or cannot
be accessed without specifying its full path in the command line.

If it's the former case, install Git on your computer. If it's the latter, try
to place the Git executable in a directory in `$PATH` (e.g. `/usr/bin/`) or add
the directory where the Git executable lies in to `$PATH`.

**Technical information**

To detect if Git is installed, `reveal-init` runs `-z $(command -v git)` and see
if it's true.
</details>


<details>
    <summary><code>$REVEAL_PATH is not set</code></summary>

**Solution**

That means `$REVEAL_PATH` is either not set or is set to an empty string. A
prompt will appear as in the following snippet:

```
WARNING $REVEAL_PATH is not set.
reveal-init won't work without $REVEAL_PATH, what now?
    1: Use the current directory as $REVEAL_PATH (temporary)
    2: Set a value for $REVEAL_PATH (temporary)
    3: Abort and set a permanent value for $REVEAL_PATH
[1|2|3]
```

3 values are valid to the prompt:
- "`1`": Use the current working directory as `$REVEAL_PATH`. This applies only
for the running execution of `reveal-init`.
- "`2`": Set a value for `$REVEAL_PATH`. Another prompt will appear and you have
to enter the desired value for `REVEAL_PATH`. If the entered path does not exit,
the program stops.
- "`3`": Stop the program and set a value for `REVEAL_PATH` (e.g. with
`export`).

Any invalid value will cause `reveal-init` to stop running.

**Technical information**

To check if `$REVEAL_PATH` is empty, `reveal-init` uses `-z "$REVEAL_PATH"`.
</details>


<details>
    <summary><code>No theme found</code></summary>

**Solution**

That means, either no theme is presented in `$REVEAL_PATH/css/theme`, or
`$REVEAL_PATH/css/theme` does not exist. Make sure the directory is presented
and there are themes presented in it as CSS files.

> **Note**: The warning may still appear even if you don't choose to have a
theme. In such a case, you can ignore the warning. But seriously, what's a
slide deck without a theme?

**Technical information**

```shell
! [ -d "$REVEAL_PATH"/css/theme ] || [[ -z $(ls "$REVEAL_PATH"/css/theme) ]]
```

If the above evaluates to true, `reveal-init` assumes that there's no theme
available and pop the warning message.
</details>


<details>
    <summary>
        <code>$REVEAL_PATH/lib/js/head.min.js not found, plugins won't be
        loaded</code>
    </summary>

**Solution**

Make sure `$REVEAL_PATH/lib/js/head.min.js` is presented. It is included in
every untouched clone of the Reveal.js repository. `head.min.js` is required to
get plugins workin'. If it is not presented, `reveal-init` will ignore the
plugins you've listed with `--plugin` or `--plugins`.

**Technical information**

`reveal-init` assumes that `head.min.js` is not presented using the following
conditional statement.

```shell
! [ -f "$REVEAL_PATH"/lib/js/head.min.js ]
```

Even if `head.min.js` is presented on your computer, please make sure that it
is sitting in the right place (that is, inside `$REVEAL_PATH/lib/js`).
</details>


<details>
    <summary><code>No plugin found</code></summary>

**Solution**

Make sure there are plugins presented in `$REVEAL_PATH/plugin` as directories.
In each of those directories, there must be a main JavaScript file to be loaded
from in `index.html`.

**Technical information**

To tell if there is any plugin available or not...

- Before `reveal-init` 2.1:

```shell
! [ -d "$REVEAL_PATH"/plugin ]
```

- `reveal-init` 2.1 and beyond:

```shell
! [ -d "$REVEAL_PATH"/plugin ] || [[ -z $(ls -A "$REVEAL_PATH/plugin") ]]
```
</details>


<details>
    <summary>
        <code>Failed to get plugin '$plugin''s JavaScript file to load from,
        please do this manually</code>
    </summary>

**Solution**

Every Reveal.js plugin is (and should be) presented as a directory that
contains the plugin's JavaScript file to load from (called the main JavaScript
file) and possibly other assets like images, README, license, etc.. The
warning pops up if `reveal-init` can't find the main JavaScript file. If you
don't ever want to get this warning message, name every plugin's main
JavaScript file "`index.js`", but care should be taken when doing this if
there exist other files that refer to the JavaScript file with its original
name.

In conclusion, one practical action to do when this warning message is
encountered is to manually edit the `index.html` file so that the plugin gets
loaded.

**Technical information**

Assume a plugin's name is `plugin-js`. `reveal-init` attempts to search the
plugin's main JavaScript file by checking if any of these files exists (listed
in order):
- `plugin-js.min.js`
- `plugin-js.js`
- `plugin.min.js`
- `plugin.js`
- `plugin.min.js` (in this case, a duplicate)
- `plugin-js`
- `script.js`
- `index.js`

Code here (version 1.1 RC and up):

```shell
# Guess plugin's index JavaScript file from the plugin's directory name

posb_fname=("$plugin.js" "${plugin:0:${#plugin}-3}.js" "$plugin" "script.js" "index.js")

for tfname in ${posb_fname[@]}
do
    if [[ -f "$dirname"/plugin/$plugin/${tfname:0:${#tfname}-3}.min.js ]]
    then
        js_indexf=${tfname:0:${#tfname}-3}.min.js
        break
    elif [[ -f "$dirname"/plugin/$plugin/$tfname ]]
    then
        js_indexf=$tfname
        break
    fi
done

if [ -z $js_indexf ]; then
    warn "Failed to get plugin '$plugin''s JavaScript file to load from, please do this manually"
    continue
fi
```
</details>

Errors
------

Select the error message you are receiving to see the solution.

<details>
    <summary><code>Directory '$1' exists</code></summary>

**Solution**

This means that the directory you want to initiate your new slide deck in is
already presented. Try a different directory name or remove the presented
directory.

**Technical information**

```shell
[ -d "$1" ] && err "Directory '$1' exists" && exit 1
```
</details>
