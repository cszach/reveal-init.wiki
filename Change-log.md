Jump to version
---------------

- **Latest**: [2.1](#21)
- 2.x: [**2.1**](#21) [**2.0**](#20) [2.0-rc](#20-release-candidate)
- 1.x: [**1.1**](#11) [1.1-rc](#11-release-candidate) [1.1-alpha](#11-alpha)
    [**1.0**](#10) [1.0-beta](#10-beta) [1.0-alpha](#10-alpha)

2.1
---

:heavy_check_mark: :heavy_check_mark: :heavy_check_mark: **Latest version**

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
