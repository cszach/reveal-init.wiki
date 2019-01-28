<h1 align="center">Hey there!</h1>

You have reached the _Advanced usage_ wiki page. The purpose of this page is to
give you a complete documentation on using `reveal-init`'s advanced options -
which are the options that haven't been introduced in the
[_Getting Started_][start] page. If you haven't read that page, you may want to
do so first before reading this wiki page.

[start]: Getting-Started

Table of Content
----------------

1. [Before you start](#before-you-start)
2. [Setting the presentation's title](#setting-the-presentations-title)
3. [A special value for `--header`](#a-special-value-for---header)
4. [Tab length preference](#tab-length-preference)
5. [Empty slides](#empty-slides)
    - [Example situation](#example-situation)
6. [Temporary `REVEAL_PATH`](#temporary-reveal_path)
7. [Importing all themes](#importing-all-themes)
8. [Generic options](#generic-options)
    1. [Viewing help with `-h`](#viewing-help-with--h)
    2. [`-v`](#-v)
9. [Conclusion](#conclusion)
10. [What's next?](#whats-next)

Before you start
----------------

It is preferred to learn by doing, so before we begin, start by creating a
directory named "`Slides`" in your home directory. You can do so by using your
favorite file manager (like Nautilus or Dolphin), or by using `mkdir` in the
command line:

```shell
mkdir ~/Slides
```

Feel free to name the directory anything other than "`Slides`", but the name
"`Slides`" will be used throughout this page.

Now move to the directory you just created:

```shell
cd ~/Slides
```

Setting the presentation's title
--------------------------------

A Reveal.js slide deck is essentially a web page. And like any other web page,
it may have a title, which is declared by the HTML's `<title>` tag. The title is
normally displayed in the web browser's tab.

To set a title for your slide deck, use the `-t` option (or its longer
equivalence, `--title`):

```shell
reveal-init --title "WebGL and its power | Adam M." webgl
```

If you peek inside `webgl/index.html`, you should see that there's the `<title>`
tag inside `<head>`:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

        <title>WebGL and its power | Adam M.</title>
```

And if you view the slide deck using a web browser, you should see the title in
the browser's tab.

![](img/advanced_usage/title.png)

Now delete the `webgl` directory and move on.

```shell
rm -r webgl
```

A special value for `--header`
------------------------------

As previously introduced in the _Getting Started_ wiki page, the `--header`
option creates the slide deck's first slide and add a level-1 header to that
slide. Often times, the header's text content is the same as the title. In that
situation, you do not have to type the text twice; you can pass the string
"`_TITLE`" to the `--header` option.

```
reveal-init --title "WebGL and its power" --header _TITLE -f league webgl
```

![](img/advanced_usage/title-header.png)

As you can see, the text "WebGL and its power" appears as both the title (as
seen in the browser's tab) and the header (as seen in the first slide). The
header appears to be capitalized, but that's what the League theme's CSS does to
it, so it's okay.

**Notes**:
- There's no special value for `--title`. That means you **cannot** do something
like `--title _HEADER` to achieve the same effect.
- If you set "\_TITLE" as the value for the `--header` option, yet does not
invoke the `--title` option, the `--header` option won't make any effect, or in
other words, no header for you.

Tab length preference
---------------------

By default, `reveal-init` uses 4-space tabs when creating `index.html`. If you
prefer 2-space tabs, invoke `--short-tab`.

There's also an inverse, which is `--long-tab`, that tells `reveal-init` to use
4-space tabs. This makes `--long-tab` seem to be redundant because `reveal-init`
uses 4-space tabs by default, but the presence of it enables a trick in
`reveal-init`'s usage. This will be apparent in [_Tricks_](Tricks).

Empty slides
------------

Sometimes, you need to create a presentation that you've already known how many
slides will be in the slide deck. Here's an example.

- - -
### Example situation

A student is asked to present her thoughts on a recent global event. So she
decides to use a slide deck to aid her presentation. And that's going to be a
Reveal.js slide deck of course. She comes up with a plan for the slide deck as
follows:

- There must be an "intro" slide and an "outro" slide, so that's 2.
- The opinion is introduced in 1 slide.
- The student has 3 arguments to argue that her opinion is legit. Each argument
is begun by an introducing slide and a following slide that shows the argument
in details. So that's 6 slides.
- Conclusion in 1 slide.
- The student has a quote from a prominent figure involved in the event and
wants to present it in a separated slide, so that's another slide for it.

So it appears that the slide deck is going to contain 11 slides.
- - -

In that situation, the `-n` option might help. `-n` allows you to generate as
many empty slides as you want. The option must be followed by a whole number,
which is the input value for the option. Try running this, for example, to
generate a slide deck with 10 empty slides.

```shell
reveal-init -n 10 -f sky --header "My point of view" my_view
```

View the new slide deck in a graphical web browser. There should be 11 slides
in total, the first slide being non-empty (as it includes a header) followed by
10 empty slides.

![](img/advanced_usage/slides.gif)

> **Note**: In a Reveal.js slide deck, there can be vertical slides, but
`reveal-init` can only create horizontal slides.

> **Note**: The `-n` option might seem to be a redundant option, as you can
create slides on your own by adding `<section>` tags. Well, that's why `-n`
wasn't introduced earlier in the tutorial.

Temporary `REVEAL_PATH`
-----------------------

There exists situations where you wish to use a different path as `REVEAL_PATH`,
but not permanently. In such situations, re-exporting the `REVEAL_PATH` variable
is fine, but `reveal-init`'s `-d` option allows you to achieve the same goal.
The `-d` argument itself must be followed by a path, which is the path to
another Reveal.js clone.

1. Copy the fine clone of Reveal.js to another directory in your home directory
& name it "`reveal.js-test`"

```shell
cp -r $REVEAL_PATH ~/reveal.js-test
```

2. Remove the `js` directory in `~/reveal.js-test`

```shell
rm -r ~/reveal.js-test/js
```

3. Execute `reveal-init` to create a new slide deck, taking `~/reveal.js-test`
as `REVEAL_PATH`

```shell
reveal-init -d ~/reveal.js-test deck-02
```

You should see something like this printed on the terminal, otherwise something
is wrong with `reveal-init`:

```
Checking $REVEAL_PATH...
ERROR /home/you_create/reveal.js-test/js/reveal.js not found.
FATAL Fix the above problem(s) and try again.
```

`reveal-init` yields an error because `reveal.js` is missing. That's because you
deleted the `js` directory in `~/reveal.js-test` earlier, and `reveal.js` is
normally located in that directory.

`reveal.js` must be presented in order for a Reveal.js slide deck to work.
That's why `reveal-init` does not create any new slide deck if `reveal.js` is
absent.

4. Run `reveal-init` again, but without the `-d` option

```shell
reveal-init deck-02
```

A new slide deck has been generated at `deck-02`. This shows that the `-d`
option only takes effect in executions of `reveal-init` with the presence of the
`-d` option.

**Conclusion**: The example above shows that `-d` is handy in testing
`reveal-init`.

Importing all themes
--------------------

Sometimes, it is reasonable to import all themes instead of just one. Such a
situation exists when...
- ...you haven't decided on any theme yet
- ...you want to switch between themes (e.g. with the help of a plugin like
[Menu](https://github.com/denehyg/reveal.js-menu))
- ...and more

To import all themes, just specify "all" as the value for the `-f` option:

```shell
reveal-init -f all deck-03
```

> **Note**: Importing a theme means copying the theme's CSS file and its SCSS
source.

Generic options
---------------

Like most command line applications, `reveal-init` has generic options.

### Viewing help with `-h`

Help information is included within the `reveal-init` program itself and is
accessible by using the `-h` option.

```shell
reveal-init -h
```

Equivalent options are `--help` and `?`. The option to view help information
must be given as the _first_ argument to `reveal-init`. All arguments that come
after it are ignored.

### `-v`

To view what version of `reveal-init` you are using, invoke `-v`:

```shell
reveal-init -v
```

The option also has a longer equivalent option: `--version`. Like `-h` and its
equivalence options, the option to view the program's version must be given as
the _first_ argument to the program and all arguments that follow after are
ignored.

Conclusion
----------

You've reached the end of this wiki page. With all the options and features of
`reveal-init` in mind, you should now be able to make extensive use of
`reveal-init` to achieve more and to be more productive as a happy Reveal.js
user. Feel free to leave the wiki and move on, or get to know some tricks that
are possible with `reveal-init` by reading [_Tricks_](Tricks).

> **P.S.** Don't forget to delete `~/Slides`.

What's next?
------------

- [All `reveal-init` options summarized in a table][ll1]
- Seeing errors? Know how to solve them by reading
[_Diagnosing errors & warnings_](Diagnosing-errors-&-warnings)
- Learn some [tricks](Tricks) to be even more productive in the terminal
- `reveal-init` is in the Public Domain. Learn how to be more ethical as a
software developer by reading
[_License & Supporting the Public Domain_][ll2]

[ll1]: https://github.com/NOVAglow/reveal-init/wiki/Summary-Table:-Options
[ll2]: License-&-Supporting-the-Public-Domain
