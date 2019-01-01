Welcome!
--------

Glad that you are here. If you still don't get what `reveal-init` is about or
you are not sure how to use it, then you have come to the right place. This
page will guide you through `reveal-init`'s most common usages in an
understandable language.

But first, let's get to know what `reveal-init` is. It's not a big thing.

### What is `reveal-init`?

`reveal-init` is essentially a small program that you can run to start a new
Reveal.js presentation project.

If you don't know what Reveal.js is, you should probably [check it out
first](https://github.com/hakimel/reveal.js). It's an awesome framework that
you can use to build a presentation using Web technologies, such as HTML, CSS,
JavaScript,...all the things possible on the Web. Reveal.js is beloved by
thousands of people and I ([@NOVAglow](https://github.com/NOVAglow)) am one of
them.

Some of the presentations made using Reveal.js are:
- [Introduction to Reveal.js](https://revealjs.com)
- [Visualizing 50 years of The Rolling Stones](http://rollingstones.vizzuality.com/) (a really good one!)
- [How to MicroPython](https://fragmuffin.github.io/howto-micropython/)
- [WebGL through three.js](http://www.dimroc.com/reveal.js-threejs/)

> _You can see a lot more [here](https://github.com/hakimel/reveal.js/wiki/Example-Presentations)._

A Reveal.js presentation is basically a web page that is designed to _look
like_ a presentation slide deck. And just like web projects, Reveal.js
presentation projects are stored inside folders in computers. In order to use
Reveal.js, you first clone the Reveal.js project (which results in a folder
containing the project's files on your computer), and modify the files (such
as `index.html` in order to make your own presentation slides content).

However, the Reveal.js project folder contains a lot of files that you might
not want to include in your own presentation project. Such files are, either
for testing purposes, or for developers contributing to the Reveal.js
project. Those unwanted files are bower.json, package.json, CONTRIBUTING.md,
the ones in the `test` folder,...just to name a few.

As someone who just wants a presentation, you might find it a burden to delete
those unnecessary files. Of course, you might leave them alone, but that would
consume an amount of data space on your computer, and make your presentation
project heavier. I'm sure a lot of people don't want that outcome.

This is where `reveal-init` kicks in. `reveal-init` is a program that does the
following:

1. Collect the necessary files from an existing Reveal.js project folder in
the user's computer
2. Make a new folder which serves as a presentation project folder
3. Put the collected files in the new folder

The benefits?

- It saves your time (i.e. makes you more productive)
- It saves your energy
- It saves your disk space

`reveal-init` is nothing big. It might be a small script among thousands of
scripts you run on your computer everyday. But I really hope it will make your
life just a bit easier.

With all of that being said, let's begin learning how to get `reveal-init`
running on your computer.
