Jump to version
---------------

<table>
    <tr>
        <td align="center"><b>Latest stable</b></td>
        <td align="center"><a href="#21"><b>2.1</b></a></td>
    </tr>
    <tr>
        <td align="center"><b>Latest unstable</b></td>
        <td align="center"><a href="#30-release-candidate"><b>3.0-rc</b></a></td>
    </tr>
    <tr>
        <td align="center"><b>3.x</b></td>
        <td align="center"><a href="#30-release-candidate">3.0-rc</a></td>
        <td align="center"><a href="#30-beta">3.0-beta</a></td>
        <td align="center"><a href="#30-alpha">3.0-alpha</a></td>
    </tr>
    <tr>
        <td align="center"><b>2.x</b></td>
        <td align="center"><a href="#21"><b>2.1</b></a></td>
        <td align="center"><a href="#20"><b>2.0</b></a></td>
        <td align="center"><a href="#20-release-candidate">2.0-rc</a></td>
    </tr>
    <tr>
        <td align="center"><b>1.x</b></td>
        <td align="center"><a href="#11"><b>1.1</b></a></td>
        <td align="center"><a href="#11-release-candidate">1.1-rc</a></td>
        <td align="center"><a href="#11-alpha">1.1-alpha</a></td>
        <td align="center"><a href="#10"><b>1.0</b></a></td>
        <td align="center"><a href="#10-beta">1.0-beta</a></td>
        <td align="center"><a href="#10-alpha">1.0-alpha</a></td>
    </tr>
</table>

3.0 Release Candidate
---------------------

:heavy_exclamation_mark: **Latest unstable version**

- Added the `--delete-log` option to delete log files in `/tmp`
- `--ls-themes` & `--ls-plugins` can now be used with the `-d`/`-D` option
- Added some aliases to existing options
- Re-implemented how reveal-init imports plugins, themes and `lib` files: Files
with space characters in their names can now be imported with no problem and
arguments can be overridden
- Importing `lib` files: reveal-init now preserves the directory structure in
`lib` (e.g. import `$REVEAL_PATH/lib/css/zenburn.css` -> `css/` is created and
`zenburn.css` is moved into `lib/css/` instead of `lib/`)
- Reformatted code

3.0 Beta
--------

- Added the `--ls-themes` and `--ls-plugins` options
- Updated help information
- Updated log messages (now print "`$REVEAL_PATH`" instead of the actual
`REVEAL_PATH` for reduced log messages' length)
- Fixed various things (notably the plugin import bug, see the commits for more
details)

3.0 Alpha
---------

- Logging implemented (+ log file and the `--verbose` option for verbose
logging)
- `-v` is now equivalent to `--verbose` instead of `--version`
- Added the `-c` & `--check` options to test `REVEAL_PATH`
- Added the `--lib` option to let the user choose what to copy from
`REVEAL_PATH/lib`
- Fixed various things (see the commits for more details)

2.1
---

:heavy_check_mark: **Latest stable version**

- Minor fix
- Add support for themes and plugins that are presented as hidden files

2.0
---

- Added support for directories whose names contain whitespace (e.g. `my view`)

2.0 Release Candidate
---------------------

- Implement option `--git` to initiate project as a Git repository
- Patch a security issue (related to binaries and paths on UNIX-like operating
systems)
- Add support to create directories whose names start with a double dash `--`

1.1
---

Version bumped. Nothing else changed since 1.1 RC.

1.1 Release Candidate
---------------------

- Add `-v` option (same as `--version`)
- Remove `--help-page` option
- Optimize
- Small fix

1.1 Alpha
---------

- Implemented `-d` option (which lets the user uses a custom $REVEAL_PATH
temporarily)
- `reveal-init` now tries to find the correct index JavaScript file of each
plugin (an important fix!)

1.0
---

Minor changes.

1.0 Beta
--------

- Fix miscellaneous `stdout` logging mistakes
- Add `--version` option
- Error checking improved

1.0 Alpha
---------

First (pre-)release. Features:

- Custom theme & plugins
- Pre-generate empty horizontal slides
- Add `<title>` and `<h1>`
- Tab length preference
