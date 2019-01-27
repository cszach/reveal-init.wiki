<h1 align="center">Hey there!</h1>

You have reached the _Advanced usage_ wiki page. The purpose of this page is to
give you a complete tutorial on using `reveal-init`'s advanced options - which
are the options that haven't been introduced in the [_Getting Started_][start]
page. If you haven't read that page, you may want to do so first before reading
this wiki page.

[start]: Getting-Started

Table of Content
----------------

1. [Before you start](#before-you-start)
2. [Setting the presentation's title](#setting-the-presentations-title)
3. [A special value for `--header`](#a-special-value-for---header)
4. [Tab length preference](#tab-length-preference)
5. [Empty slides](#empty-slides)
    - [Example situation](#example-situation)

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
"`Slides`" will be used throughout this tutorial.

Now move to the directory you just created:

```shell
cd ~/Slides
```

Okay! Let's go!

Setting the presentation's title
--------------------------------

A Reveal.js slide deck is essentially a web page. And like any other web page,
it may have a title, which is declared by the HTML `<title>` tag. The title is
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

By default, `reveal-init` use 4-space tabs when creating `index.html`. If you
prefer 2-space tabs, invoke `--short-tab`.

There's also an inverse, which is `--long-tab`, that tells `reveal-init` to use
4-space tabs. This makes `--long-tab` seems to be redundant because
`reveal-init` uses 4-space tabs by default, but the presence of it enables a
trick in `reveal-init`'s usage. This will be clear in [_Tricks_](Tricks).

Empty slides
------------

Sometimes, you need to create a presentation that you've already known how many
slides will be in the slide deck. Here's an example.

- - -
### Example situation

A student is asked to present her thoughts on a recent global event. "Oh, what a
rare occasion to show everyone that I'm a true JavaScript ninja.", she thought.
So she decides to use a slide deck to aid her presentation. And that's going to
be a Reveal.js slide deck of course. She comes up with a plan for the slide deck
as follows:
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
